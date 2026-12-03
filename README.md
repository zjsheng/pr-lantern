# PR Lantern

Find the pull requests you opened across public GitHub repositories and turn a filtered list into a Markdown report. One HTML file runs in your browser. No build, sign-in, or token required.

## Get started

1. [Open PR Lantern](https://zjsheng.github.io/pr-lantern/) or [download the ZIP](https://github.com/zjsheng/pr-lantern/archive/refs/heads/main.zip), extract it, and open **index.html** in a modern browser.
2. Enter a GitHub username with or without `@` and press **Enter**.
3. Choose **Merged** to see accepted changes. Type a repository name, part of a title, or a number like `#123` to narrow the list.
4. Select **Export Markdown** to save the visible results with links, status, UTC update dates, and titles.

To review outstanding work, choose **Open** for non-draft PRs or **Draft** for work in progress. **Closed** means closed without merging.

## What gets sent to GitHub?

Your browser sends the username and pagination parameters directly to [GitHub Search](https://docs.github.com/en/rest/search/search#search-issues-and-pull-requests) over the internet. Requests omit credentials and explicitly select public PRs. Filtering and export happen locally. There is no analytics service or local database.

GitHub returns up to 100 results per page, most recently updated first. **Load more** fetches another page, up to 1,000 results per search. Counts cover loaded results. Export includes only those matching the current filters. If GitHub rate-limits a request, wait before retrying.

## 中文使用说明

[在线使用](https://zjsheng.github.io/pr-lantern/)，或[下载压缩包](https://github.com/zjsheng/pr-lantern/archive/refs/heads/main.zip)并解压，双击 **index.html**。输入 GitHub 用户名后按回车，可以按状态、仓库、标题或编号筛选，再点 **Export Markdown** 导出当前结果。查询需要联网，仅访问公开 PR，无需登录。超过 100 条时，点击 **Load more** 加载更多。

## License

[MIT](LICENSE) © 2026 zjsheng
