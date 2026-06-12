# Research: sources/linux/arch/sh/include/asm/bitops-op32.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/bitops-op32.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Functions or entry points: `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`, `arch___test_and_set_bit`, `arch___test_and_clear_bit`, `arch___test_and_change_bit`.
- Key macros or constants: `__ASM_SH_BITOPS_OP32_H`, `BITOP_LE_SWIZZLE`, `BYTE_NUMBER(nr)`, `BYTE_OFFSET(nr)`, `arch_test_bit`, `arch_test_bit_acquire`.

## Control Flow
The main flow is organized around `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`, `arch___test_and_set_bit`, `arch___test_and_clear_bit`, `arch___test_and_change_bit`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<linux/bits.h>`, `<asm-generic/bitops/non-instrumented-non-atomic.h>`.

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.
- Call-level integration is visible through symbols such as `arch___set_bit`, `arch___clear_bit`, `arch___change_bit`, `arch___test_and_set_bit`, `arch___test_and_clear_bit`, ....

## Risks
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
