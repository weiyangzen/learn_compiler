# Research: sources/llvm-project/clang/lib/Driver/Tool.cpp

Source group: `group-004899-efd7b1d00586`
Grouped report: `Docs/researches/groups/group-004899-efd7b1d00586_research.md`

## `sources/llvm-project/clang/lib/Driver/Tool.cpp`
- Purpose: small implementation file for `Tool` base-class construction/destruction and default multiple-output job handling.
- Important symbols:
  - `Tool::Tool`: stores long/short tool names and owning `ToolChain`.
  - `ConstructJobMultipleOutputs`: default implementation asserts only one output and forwards to single-output `ConstructJob`.
- Dependencies: `ToolChain`, `Compilation`, `JobAction`, `InputInfo`.
- Integration role: common base behavior for concrete driver tools; multi-output support is opt-in for subclasses that override the default.
- Risks: the default assert means any tool producing multiple outputs must override this path or the driver will fail in assertions.
- Study notes: this file is tiny, but the assert documents a key design assumption: most driver tools are single-primary-output by default.
