# Research: sources/linux/lib/zlib_dfltcc/dfltcc_util.h

## Purpose
`dfltcc_util.h` provides the low-level wrapper around the s390 DFLTCC instruction plus small utilities for feature-bit handling and parameter eligibility checks.

## Important APIs/Data Structures
- `dfltcc_cc` enumerates condition-code outcomes from the instruction.
- `dfltcc()` is an inline assembly wrapper for QAF, GDHT, CMPR, and XPND operations.
- Constants define function numbers, the circular history flag, history buffer sizing, and function-mask handling.
- `is_bit_set()`, `turn_bit_off()`, and `dfltcc_are_params_ok()` support feature and stream-parameter validation.
- `oesc_msg()` is declared for shared error-message formatting.

## Control Flow
`dfltcc()` loads instruction operands into fixed registers, emits the `.insn rrf,0xb9390000` DFLTCC instruction, captures the condition code, updates caller operand pointers/lengths, and unpoisons the parameter and output memory ranges for KMSAN depending on the operation. Eligibility helpers are simple bit tests and checks for supported compression level mask, 32 KiB history, and default strategy.

## Dependencies
It depends on `dfltcc.h` for parameter block definitions, `<linux/kmsan-checks.h>` for memory unpoisoning, and `<linux/zutil.h>` for zlib types.

## Integration Points
Both deflate and inflate DFLTCC implementations call `dfltcc()` for all hardware operations. The KMSAN unpoisoning ensures sanitizer builds understand that inline assembly initialized memory. `dfltcc_are_params_ok()` centralizes the stream constraints used by `dfltcc_can_deflate()`.

## Risks
The inline assembly register contract is architecture-specific and must match the DFLTCC instruction ABI exactly. Incorrect unpoison lengths can hide sanitizer issues or leave false positives. The enum aliases condition code 2 for both short/corrupt operand interpretations, so callers must interpret it in operation context.

## Test/Build Signals
Only s390 builds with the relevant assembler support can compile this path. Runtime tests should force each operation type and verify pointer/length deltas, condition-code handling, and sanitizer-clean execution under KMSAN-enabled builds where possible.
