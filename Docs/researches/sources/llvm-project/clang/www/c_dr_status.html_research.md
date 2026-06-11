# Research: sources/llvm-project/clang/www/c_dr_status.html

Source group: `group-006138-49acd5dd3ba0`
Grouped report: `Docs/researches/groups/group-006138-49acd5dd3ba0_research.md`

## `sources/llvm-project/clang/www/c_dr_status.html`
- Purpose: large manually maintained status matrix for C defect report support in Clang, spanning C89 through C17 DRs.
- Important structure/config: inline CSS classes encode support state (`none`, `partial`, `unreleased`, `full`, `na`, `unknown`, `open`), row IDs support deep-linking, and `tr:target` highlights a selected DR. Some cells use `<details><summary>` to explain partial support.
- Dependencies / integration: depends on `menu.css`, `content.css`, SSI menu include, and many external WG14 DR links plus the LLVM GitHub issue tracker. The page is self-contained HTML data rather than generated from a schema in the visible source.
- Risks / study notes: the table is extensive and fully hardcoded, so consistency/staleness are the main risks. The content distinguishes compiler support from library `N/A` cases and sometimes notes versioned availability (`Clang 3.8`, `Clang 3.6`), which makes it a useful conformance reference. Inline CSS includes a `//`-style commented line, which is not valid CSS syntax and signals hand-edited legacy markup.
