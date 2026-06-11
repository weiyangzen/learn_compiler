# Research: sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymContext.cpp

Source group: `group-006324-31d77be8fcff`
Grouped report: `Docs/researches/groups/group-006324-31d77be8fcff_research.md`

## `sources/llvm-project/llvm/lib/DebugInfo/GSYM/GsymContext.cpp`
- Purpose: `DIContext` adapter backed by a `GsymReader`.
- Important symbols: `fillLineInfoFromLocation`, `getLineInfoForAddress`, `getLineInfoForAddressRange`, `getInliningInfoForAddress`, and stubs for unsupported locals/data-address queries.
- Dependencies: `GsymReader`, `DIContext`/`DILineInfo*`, and `sys::path`.
- Integration role: exposes GSYM as a debugger-style line/inlining lookup provider.
- Risks: `getLineInfoForAddressRange` is visibly incomplete; it iterates line entries but never populates the returned `DILineInfoTable`. Several APIs intentionally return empty results because GSYM lacks the needed data model.
- Study notes: file-path behavior is mostly “absolute if possible”; relative-path requests degrade to absolute because GSYM stores only dir/base pairs.
