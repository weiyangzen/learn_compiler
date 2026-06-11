# Research: sources/llvm-project/clang/www/c_status.html

Source group: `group-006139-018917f97334`
Grouped report: `Docs/researches/groups/group-006139-018917f97334_research.md`

## `sources/llvm-project/clang/www/c_status.html`

Purpose: hand-maintained Clang website page documenting C language standard support status across `C2y`, `C23`, `C17`, `C11`, `C99`, and `C89`. It is a status matrix plus proposal-by-proposal tracker, not executable logic.

Important symbols/configuration:
- Pulls shared site assets via `menu.css`, `content.css`, and SSI include `menu.html.incl`.
- Defines local status classes: `.none`, `.partial`, `.unreleased`, `.unknown`, `.full`, `.na`; these encode support state by background color.
- Uses anchored sections and row ids such as `#c2y`, `#c2x`, `#c11`, `#TS18661`, `#_BitInt`, `#typeof`, `#_Countof`, `#annex-g`.
- Relies heavily on `<details open>` for collapsible feature tables.
- Encodes minimum Clang-version claims directly in table cells, so the page is effectively a manually curated compatibility database.

Dependencies and integration role:
- Integrates into the Clang website as standards-conformance documentation.
- Links outward to WG14 proposal documents, Clang defect-report page `c_dr_status.html`, LLVM issue tracker labels, and some library/toolchain context in explanatory notes.
- Depends on shared CSS for visual consistency; local inline CSS supplies the standards-status color legend not present in `content.css`.

Risks:
- High staleness risk: version claims and proposal support are duplicated as static HTML.
- Visible consistency issues suggest manual drift:
  - C2y has two rows for `N3622` (“Allow calling static inline within extern inline”), once `Clang 22` and later `Unknown`.
  - C23 “Harmonizing static_assert with C++” links to `n2265.pdf` but displays `N2665`.
  - C23 “Sterile characters” links to `n2686.pdf` while the row title cites `n2688`.
- Markup quality is uneven:
  - `Improved tag compatibility` appears to miss a closing `</td>` before `</tr>`.
  - One C99 row contains malformed `<br \>`.
- The page mixes “Yes” with versioned entries, which may obscure when support actually landed.
- Several entries marked “Unknown” or “Partial” include nuanced caveats that downstream readers could miss if they only scan colors.

Study notes:
- Treat this as documentation of language-mode flags and proposal tracking, not as authoritative implementation proof.
- The most ABI/toolchain-relevant notes are the caveats around `_Complex` runtime support, Annex F / IEC 60559 behavior, `restrict` optimization limits, and target-specific floating-point exceptions.
- The page is useful for mapping front-end features to minimum Clang versions and for locating standards papers tied to specific language features.
