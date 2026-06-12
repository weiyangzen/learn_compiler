# Research: sources/linux/arch/x86/lib/clear_page_64.S

## Purpose
Provides 64-bit page-clearing primitives: a raw unrolled page zeroer and a fault-tolerant user-memory clearing helper with exception recovery.

## Important APIs/Data Structures
- Exports `__clear_pages_unrolled` and `rep_stos_alternative`.
- `__clear_pages_unrolled` assumes `%rax` is zero and writes 64-byte chunks.
- `rep_stos_alternative` returns remaining uncleared bytes in `%rcx`.

## Control Flow
- `__clear_pages_unrolled` shifts the byte count into 64-byte units and emits eight `movq` stores per loop iteration.
- `rep_stos_alternative` selects among byte, 8-byte, and 64-byte unrolled stores based on length, then falls back to a byte tail.
- Exception-table fixups redirect failed stores back into the byte tail so the remaining count can be computed precisely.

## Dependencies
- Includes export/linkage/cfi/objtool headers and `asm/asm.h`.
- Depends on x86 exception-table user-access conventions.

## Integration Points
- Used by 64-bit x86 memory-management or usercopy code that needs fast zeroing with explicit leftover-byte reporting.
- Selected into 64-bit builds by `arch/x86/lib/Makefile`.

## Risks
- Semantics depend on `%rax` already containing zero for both entry points.
- Fault fixups intentionally may clear some bytes twice; callers must only care about the residual count.
- Assembly alignment and no-endbr annotations matter for objtool and no-instr correctness.

## Test/Build Signals
- Built only on 64-bit x86.
- Exported symbols and exception tables must assemble/link correctly; runtime validation comes from page-zeroing correctness and usercopy fault behavior.
