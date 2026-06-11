# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.cpp

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.cpp`
- Purpose: implements Haiku linker behavior and system include/lib path setup.
- Important symbols/config:
  - `haiku::Linker::ConstructJob()` builds a mostly GNU-style link line but with Haiku-specific start/end files and runtime libs.
  - It claims many irrelevant driver args (`-g`, `-emit-llvm`, `-w`, `-pie`, `-rdynamic`, pthread flags) to suppress warnings.
  - Startup objects: `crti.o`, `crtbeginS.o`, optional `start_dyn.o`, `init_term_dyn.o`, then matching `crtendS.o`, `crtn.o`.
  - Default libs include OpenMP runtime, C++ stdlib, optional Fortran runtime, sanitizer deps, `-lgcc`, `-lgcc_s`, and `-lroot`.
  - `AddClangSystemIncludeArgs()` hardcodes Haiku header layout under `/boot/system/...`.
- Dependencies: `Generic_ELF`, sanitizer helpers, LTO/OpenMP/Fortran runtime helpers, `clang/Config/config.h` for configured include dirs.
- Integration role: this is the Haiku-specific adaptation layer over the generic ELF driver, mainly affecting link choreography and include path discovery.
- Risks:
  - The linker unconditionally pushes `-shared`, which looks surprising and is worth checking against intended Haiku linker semantics.
  - Include path list is long and hardcoded; distro/layout drift would require source changes unless `C_INCLUDE_DIRS` is configured.
  - `-rdynamic` and pthread options are treated as no-ops.
- Study notes: compare this against `Linux.cpp` to see how much of Haiku support is path/runtime customization rather than fundamentally different driver structure.
