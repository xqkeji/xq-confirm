# xq-confirm
基于Bootstrap5的Modal组件实现的确认提示框，支持确认按钮、取消按钮的回调，同时也可以自动确认和自动取消，不依赖Jquery库文件和Vue、React等框架技术。

## Install 安装

```bash
npm i xq-confirm
```

在代码中引入xq-confirm

```ts

import xqConfirm from 'xq-confirm';

```
配置项信息
```ts

{
    type: 'alert',//默认只提示，要有确认按钮请使用'confirm'
    size: 'modal-sm',
    position: 'modal-dialog-centered',
    title: '提示信息',//标题
    content: '您确认要进行操作吗?',//内容
    icon: 'info',//info信息，warn警告,danger危险
    confirmButton: '确认',
    cancelButton: '取消',
    confirmButtonClass: 'btn-primary',
    cancelButtonClass: 'btn-secondary',
    confirm:()=> {},//确认回调方法
    cancel:()=> {},//取消回调方法
    autoClose: false// confirm|3000表示3秒后自动确认，cancel|3000表示3秒后自动取消
}

```


1、默认调用(提示框)

```ts

xqConfirm({

})

```
2、自定义标题与内容

```ts

xqConfirm({
    'title':'自定义标题',
    'content':'自定义内容'
})

```

2、设置图标（info,warn,danger三种，也可以指定bootstrap-icon的一个图标样式
```ts

xqConfirm({
    icon:'info'//或者warn,error等，也可以指定bootstrap-icon，例如："bi bi-info-square link-primary"
})

```

3、自动确认（type:confirm为确认框）

```ts

xqConfirm({
    type:'confirm',
    autoClose:'confirm|3000'
})

```
4、自动取消

```ts

xqConfirm({
    type:'confirm',
    autoClose:'cancel|3000'
})

```

5、确认与取消的回调

```ts

xqConfirm({
    type:'confirm',
    confirm:function(){
        alert('点击了确认')
    },
    cancel:function(){
        alert('点击了取消')
    }
})

```

## [点击查看演示](https://www.xqkeji.cn/demo/xq-confirm/)

## 同步到 Composer 资源包

推 `v*` 标签时，本机的 `.githooks/pre-push` 会把 `dist/` 的浏览器产物镜像到
[`xqkeji/xq-res-xq-confirm`](https://github.com/xqkeji/xq-res-xq-confirm) 的 `src/`（js），提交并推到它的 `main`，
PHP 站点引的 `/asset/xq-confirm/…` 因此不需要手工同步。

放在本地钩子而不是 CI，是为了**不在任何仓库里存跨仓写权限的 token**：CI 的 `GITHUB_TOKEN` 推不动别的仓库，
要走跨仓只能塞 PAT；本地钩子直接用你机器上已有的 git 凭据。

钩子由 `package.json` 的 `prepare` 在 `npm install` 时自动挂上（不在 git 仓库里会静默跳过）；没生效就手工补一次：

```bash
git config --local core.hooksPath .githooks
git push origin v<版本>          # 推 v* 标签即触发同步
```

钩子的行为：

- **只拦推标签**：`git push` 分支、普通提交不触发；删标签（`local_oid` 全 0）也跳过。git 没有 `pre-tag` 钩子，
  而本地 `git tag` 不等于发布（你可能只打不推），所以拦的是 push。
- **取入库的 `dist/`，不重新构建**：本包 `dist/` 是入库的，钩子直接拷那份（重新构建会把已提交的产物改脏）。
- **按目录镜像**：`dist/{js,css,images}` 里本包有哪几类就同步哪几类，资源包 `src/` 下多余的文件一并清掉，
  两边逐字节对应；某类目录为空时直接中止，不会把资源包清空。
- **自动打同名标签**：产物提交推到 `main` 后，钩子在资源包上打与 npm **同名**的 annotated 标签并推送，Packagist 随之出新版
  （同步 commit 仍会推进 `dev-main`）；一次推多个 npm 标签取最后一个当版本号，已有同名标签不覆盖，res 标签推不上去则中止本次 npm 推送；npm 与资源包号段不一致时用 `XQ_RES_TAG` 单独指定资源包标签名。
- **有差异才提交**：判过 `git diff` 再提交，产物没变就不留空提交。
- **保护性中止**（都直接挡下这次 push，避免静默漂移）：找不到资源包目录、它的 `origin` 不是 `xq-res-xq-confirm`
  （防推错仓库）、工作区有未提交改动或有未跟踪文件、有本地未推送的提交（免得把别人的 WIP 一起推上去）、
  不在 `main` 分支或处于游离 HEAD、拷贝/提交/推送任一步失败。
  干净与否按 `git diff --name-only HEAD` 的**内容**判定，不用 `git status`：`core.autocrlf=true` 下 `cp` 写进去的
  LF 文件会让 `status` 长期虚报 `M`（`diff` 却判无差异），拿它当门会把之后每次推送都拦死。
- 逃生阀：`XQ_SKIP_RES=1 git push --tags`（补打历史标签、离线时用）；目录不同时 `XQ_RES_DIR=/绝对路径/xq-res-xq-confirm`。

