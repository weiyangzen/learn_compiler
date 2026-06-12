# Research: sources/linux/arch/sh/include/asm/bitops-llsc.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/bitops-llsc.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Functions or entry points: `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`.
- Key macros or constants: `__ASM_SH_BITOPS_LLSC_H`.

## Control Flow
The main flow is organized around `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, `test_and_change_bit`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<asm-generic/bitops/non-atomic.h>`.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.
- Call-level integration is visible through symbols such as `set_bit`, `clear_bit`, `change_bit`, `test_and_set_bit`, `test_and_clear_bit`, ....

## Risks
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
