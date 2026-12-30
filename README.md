# RaccoonWare

[![RaccoonWare in a neon alley](alley-still.webp)](https://github.com/the-RaccoonWare)

[Organization profile](https://github.com/the-RaccoonWare) · [RaccoonWare](https://raccoonwa.re/) · [Der Benji](https://benjitrapp.github.io/) · [Refresh history](https://github.com/the-RaccoonWare/.github/actions/workflows/reading.yml)

## Where to contribute

| Change | Where to start | What to include |
| --- | --- | --- |
| Article or field note | [Blog sources](https://github.com/the-RaccoonWare/maldev-blog#edit-the-blog) | The article URL, your proposed edit and a way to verify it. Use synthetic data for examples. |
| Profile text or links | [Profile README](profile/README.md) | The revised copy and a preview. Leave the generated reading lists intact. |
| Code or tests | [Project repositories](https://github.com/orgs/the-RaccoonWare/repositories) | A small reproducible example and the checks you ran. |

Fork the public repository, make your change on a branch and open a pull request against the original project. The owner reviews changes before merging. Keep credentials, private logs and customer data out of issues and pull requests.

## How the reading lists work

The [refresh workflow](.github/workflows/reading.yml) checks both blogs daily at **05:23 and 17:23 UTC**. It updates three links per blog and commits only when the rendered lists change.

- **RaccoonWare** ranks article edits by Git history and links to pages in the published site.
- **Der Benji** uses the [RSS feed](https://benjitrapp.github.io/feed.xml) and falls back to the homepage if the feed is unavailable.

If a source returns fewer than three links, the workflow keeps that list, updates the other source if possible and reports a failed run. Check the [run log](https://github.com/the-RaccoonWare/.github/actions/workflows/reading.yml) before retrying with **Run workflow** on `main`. Keep both pairs of HTML comments around the generated lists.

## Artwork

[Animated banner](alley.webp) · [Still banner](alley-still.webp) · [Transparent logo](RaccoonWare.gif) · [Small mark](mark.gif)

The profile references these files by name. When renaming artwork, update the corresponding links in both READMEs.
