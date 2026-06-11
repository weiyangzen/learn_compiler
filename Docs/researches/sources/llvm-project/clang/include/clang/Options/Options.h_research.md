# Research: sources/llvm-project/clang/include/clang/Options/Options.h

Source group: `group-004806-fd444d6a3f3f`
Grouped report: `Docs/researches/groups/group-004806-fd444d6a3f3f_research.md`

## `sources/llvm-project/clang/include/clang/Options/Options.h`

- **Purpose:** Declares Clang-specific option flag/visibility enums, generated option IDs, and access to the global driver option table.
- **Important symbols/configuration:**
  - `enum ClangFlags` defines driver-side metadata bits layered on top of LLVM option flags: `NoXarchOption`, `LinkerInput`, `NoArgumentUnused`, `Unsupported`, `LinkOption`, `Ignored`, `TargetSpecific`.
  - `enum ClangVisibility` defines which tools/frontends should see an option: `ClangOption`, `CLOption`, `CC1Option`, `CC1AsOption`, `FlangOption`, `FC1Option`, `DXCOption`.
  - `enum ID` is generated from `Options.inc` via `LLVM_MAKE_OPT_ID(...)`; `OPT_INVALID` is reserved and `LastOption` terminates the generated range.
  - `getDriverOptTable()` exposes the shared `llvm::opt::OptTable` used by argument parsing.
- **Dependencies:** Depends on LLVM option infrastructure (`llvm/Option/OptTable.h`, `llvm/Option/Option.h`) and the generated `clang/Options/Options.inc`.
- **Integration role:** This is the typed bridge between TableGen-generated option definitions and C++ driver/frontend code. Other sources use these enums/IDs to classify, parse, and dispatch options.
- **Risks:**
  - Bit assignments in `ClangFlags` and `ClangVisibility` must remain non-overlapping with LLVM-reserved bits and internally consistent across generated/handwritten code.
  - Because IDs come from generated include order, stability depends on the option generation pipeline; consumers should not hardcode numeric IDs.
  - The aliasing of `ClangOption = llvm::opt::DefaultVis` is convenient but easy to misunderstand when reading multi-driver TableGen files.
- **Study notes:** Pair this with `FlangOptions.td` and generated `Options.inc` to trace how textual option definitions become concrete `OPT_*` IDs and visibility/flag masks in parser code.
