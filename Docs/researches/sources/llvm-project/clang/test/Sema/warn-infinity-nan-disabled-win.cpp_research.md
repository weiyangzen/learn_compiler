# Research: sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-win.cpp

Source group: `group-006059-37736eecc786`
Grouped report: `Docs/researches/groups/group-006059-37736eecc786_research.md`

## `sources/llvm-project/clang/test/Sema/warn-infinity-nan-disabled-win.cpp`
- Purpose: same feature area as the Linux-style file, but models Windows macro definitions where `NAN` is derived from `INFINITY`, changing which warnings should fire.
- Important symbols/config: `#define INFINITY ((float)(1e+300 * 1e+300))` and `#define NAN (-(float)(INFINITY * 0.0F))`; same matrix of `-menable-no-infs` / `-menable-no-nans` runs and verify prefixes.
- Dependencies/integration: validates Clang’s ability to attribute warnings through nested macro expansions and distinguish infinity-vs-NaN causes in Windows-style headers.
- Risks/study notes: comments note the intentional coupling of `NAN` to `INFINITY`; this file is mainly about macro-origin diagnostics, not numeric semantics alone.
