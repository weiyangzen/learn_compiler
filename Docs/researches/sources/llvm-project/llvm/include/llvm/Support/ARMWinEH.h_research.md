# Research: sources/llvm-project/llvm/include/llvm/Support/ARMWinEH.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ARMWinEH.h`
Models Windows-on-ARM/ARM64 unwind metadata layouts for `.pdata` and `.xdata`, with bitfield accessors on `RuntimeFunction`, `RuntimeFunctionARM64`, `EpilogueScope`, and `ExceptionDataRecord`. Dependencies are `ArrayRef`, little-endian integer wrappers, and `Compiler.h`; the integration role is binary inspection/emission for WinEH and tools like `llvm-readobj`. Risks are layout-sensitive asserts, architecture-specific field interpretations, and subtle helper semantics like folded stack adjust encoding and ARM-only fragment support.
