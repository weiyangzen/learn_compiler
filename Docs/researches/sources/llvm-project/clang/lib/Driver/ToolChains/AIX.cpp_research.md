# Research: sources/llvm-project/clang/lib/Driver/ToolChains/AIX.cpp

Source group: `group-004900-01d92cf501c3`
Grouped report: `Docs/researches/groups/group-004900-01d92cf501c3_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/AIX.cpp`
- Purpose: AIX-specific assembler/linker job construction and AIX toolchain policy for headers, libraries, profiling, OpenMP, and target options.
- Important symbols/config:
  - `aix::Assembler::ConstructJob` forces `as` mode with `-a32`/`-a64`, always adds `-many`, forwards `-Wa,` and `-Xassembler`, and only accepts one input.
  - `aix::Linker::ConstructJob` encodes most platform behavior: `-bnso` for static, `-bM:SRE`/`-bnoentry` for shared, address layout via `-bpT`/`-bpD`, startup objects, `-bcdtors:mbr:0:s`, `-blibpath:` from `-rpath`, export list auto-generation with `llvm-nm`, runtime libs, OpenMP libs, profiling paths, and Flang runtime integration.
  - `addTocDataOptions` normalizes the various `-mtocdata`/`-mno-tocdata` forms into a compact final CC1 representation.
  - `AddClangSystemIncludeArgs` and `AddClangCXXStdlibIncludeArgs` enforce AIX header layout, including IBM OpenXL OpenMP/libc++ paths.
  - Defaults are explicit: `GetDefaultCXXStdlibType` returns `libc++`, `GetDefaultRuntimeLibType` returns `compiler-rt`.
- Dependencies: `CommonArgs` helpers such as `AddLinkerInputs`, `addLTOOptions`, `AddRunTimeLibs`; `InstrProf` hook name for profile runtime forcing; AIX linker conventions and Clang `diag::*` diagnostics.
- Integration role: concrete AIX implementation beneath the generic `ToolChain` base. It supplies platform jobs and replaces generic include/library behavior where AIX ABI/tooling differs.
- Risks:
  - Linker command construction is order-sensitive; several comments note that certain flags must precede user-forwarded `-Wl`/`-b` options.
  - Auto-generated export lists for shared libraries depend on `llvm-nm` and temporary file plumbing.
  - Include and library paths are partially hard-coded to IBM OpenXL locations, so packaging/layout mismatches will fail at compile or link time.
  - `-mxcoff-roptr`, build-id validation, and named section enablement are OS-version-sensitive and easy to regress.
- Study notes: read `Linker::ConstructJob` as the authoritative model of AIX linking semantics; it is the densest source of ABI/platform assumptions in this subset.
