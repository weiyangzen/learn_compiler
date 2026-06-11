# Research: sources/llvm-project/clang/www/cxx_status.html

Source group: `group-006140-77b9998f63f5`
Grouped report: `Docs/researches/groups/group-006140-77b9998f63f5_research.md`

## `sources/llvm-project/clang/www/cxx_status.html`
- Purpose: static Clang website page documenting C++ language support status from C++98 through C++26 plus technical specifications and defect reports.
- Important symbols/configuration: color classes `.none`, `.partial`, `.unreleased`, `.full`, `.na`; anchored sections like `#cxx26`, `#cxx23`, `#dr`, `#ts`; support is expressed as table cells with version text, `Yes`, `No`, or expandable `<details>`.
- Dependencies: shared site assets `menu.css`, `content.css`, SSI include `menu.html.incl`; many outbound WG21 / ISO / LLVM issue links.
- Integration role: human-maintained conformance matrix for users and contributors; effectively part of Clang’s release/documentation surface rather than compiler logic.
- Risks: large hand-edited tables are easy to desynchronize from actual implementation, feature-test macros, or release numbers; repeated “Yes”/“Partial” wording is not machine-readable; some entries carry ABI/platform caveats that could be missed by casual readers.
- Study notes: useful for mapping proposal papers to Clang versions and spotting areas with explicit caveats, especially modules, coroutines, DR backports, and TS supersession history.
