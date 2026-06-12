# Research: sources/linux/arch/sh/include/asm/bitops.h

## Purpose
Architecture header for SuperH at `sources/linux/arch/sh/include/asm/bitops.h`. It defines low-level CPU, memory-ordering, cache, or bit-manipulation interfaces that higher kernel layers compile against.

## Important APIs/Data Structures
- Functions or entry points: `ffz`, `__ffs`.
- Key macros or constants: `__ASM_SH_BITOPS_H`.

## Control Flow
The main flow is organized around `ffz`, `__ffs`. Callers enter through the public or static helper functions, which then touch registers, fill descriptor structures, or defer to architecture callbacks depending on the file's role.

## Dependencies
- Included headers: `<asm/byteorder.h>`, `<asm/barrier.h>`, `<asm/bitops-grb.h>`, `<asm-generic/bitops/atomic.h>`, `<asm/bitops-op32.h>`, `<asm/bitops-llsc.h>`, `<asm/bitops-cas.h>`, `<asm-generic/bitops/non-atomic.h>`, ....

## Integration Points
- This header is pulled in by higher-level kernel code and by neighboring SH headers, so its inline contracts must remain ABI-stable within the architecture.
- Call-level integration is visible through symbols such as `ffz`, `__ffs`.

## Risks
- Header changes propagate architecture-wide; incorrect inline assembly or macro semantics can break many translation units at once.

## Test/Build Signals
- These headers are exercised broadly by SH compilation. Compiler errors, asm constraint issues, or unexpected codegen changes are the main feedback channel.
