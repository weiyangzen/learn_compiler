# Research: sources/libunwind/src/riscv/siglongjmp.S

## Purpose
Placeholder assembly for RISC-V `siglongjmp`/`longjmp` continuation labels. It exists to satisfy linkage, not to implement real nonlocal-jump semantics.

## Important APIs/Data Structures
Only symbols are `_UI_siglongjmp_cont` and `_UI_longjmp_cont`. There are no saved-register structures or helper APIs.

## Control Flow
Both labels fall through to a single `ret` instruction. The source comment explicitly calls it a dummy implementation.

## Dependencies
No substantive dependencies besides the assembler and any external symbol references that require these labels.

## Integration Points
Integrates at link time with longjmp-related unwind support by providing the expected continuation symbols.

## Risks
Main risk is explicit incompleteness: any path expecting real continuation behavior here will not get it.

## Test/Build Signals
Build signal is simple successful assembly and linkage. Runtime signal is mostly negative: callers should treat this as a stub until implemented properly.
