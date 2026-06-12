# Research: sources/linux/arch/openrisc/include/asm/bitops.h

## Purpose
This header provides bit-operation helpers and bitmap primitives for the OpenRISC port, typically as inline helpers, ABI definitions, or compile-time constants.

## Important APIs/Data Structures
- Important macros and constants include `__ASM_OPENRISC_BITOPS_H`.
- The file is built around dependencies from `<linux/irqflags.h>`, `<linux/compiler.h>`, `<asm/barrier.h>`, `<asm/bitops/__ffs.h>`, `<asm-generic/bitops/ffz.h>`, `<asm/bitops/fls.h>`.

## Control Flow
- There is no standalone runtime body here; consumers incorporate the definitions inline or at compile time.

## Dependencies
- Direct include dependencies are `<linux/irqflags.h>`, `<linux/compiler.h>`, `<asm/barrier.h>`, `<asm/bitops/__ffs.h>`, `<asm-generic/bitops/ffz.h>`, `<asm/bitops/fls.h>`, `<asm/bitops/__fls.h>`, `<asm-generic/bitops/fls64.h>`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.
- It contributes low-level ABI or primitive contracts that other OpenRISC sources compile against once the architecture is enabled in `sources/linux/arch/openrisc/Kconfig`.

## Risks
- These low-level primitives are widely reused, so off-by-one logic, overlap mistakes, or missing barriers can propagate corruption far from the original call site.
- Because this code is architecture-local, many regressions show up only when booting or running the target port rather than in generic host-side tests.

## Test/Build Signals
- Compile-time consumers should resolve macros such as `__ASM_OPENRISC_BITOPS_H` without needing fallback generic definitions.
- Architecture selftests or generic kernel paths that stress copies, atomic updates, or delay loops are the most relevant functional checks.
