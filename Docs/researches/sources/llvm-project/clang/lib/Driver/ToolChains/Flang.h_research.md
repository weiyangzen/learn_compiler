# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Flang.h

Source group: `group-004903-6b3b5898a43b`
Grouped report: `Docs/researches/groups/group-004903-6b3b5898a43b_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Flang.h`
- Purpose: declares the `tools::Flang` frontend tool and the helper methods used to lower driver arguments into `flang -fc1` arguments.
- Important symbols/config:
  - `Flang` inherits `Tool` and advertises `hasGoodDiagnostics`, integrated assembler/CPP support, and IR emission capability.
  - Private helpers partition the option-lowering logic by concern: dialect, preprocessing, LTO, PIC, targets, offloading, codegen, and debug.
  - Target-specific helper declarations mirror the per-architecture logic implemented in `Flang.cpp`.
- Dependencies visible here:
  - Driver primitives: `Action`, `Compilation`, `ToolChain`, `ArgList`.
- Integration role:
  - Clear contract point between generic driver scheduling and the Flang frontend command builder.
  - The helper list documents the intended decomposition of the large `ConstructJob` implementation.
- Risks:
  - The class surface is narrow, so behavior is concentrated in one implementation file; changes can accumulate into a very large `ConstructJob` path.
- Study notes:
  - Use the header as a map for navigating `Flang.cpp`; the method names correspond closely to the major option families handled there.
