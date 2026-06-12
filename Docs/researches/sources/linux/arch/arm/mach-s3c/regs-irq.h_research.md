# Research: sources/linux/arch/arm/mach-s3c/regs-irq.h

## Purpose
Header that centralizes #include "regs-irq-s3c64xx.h".

## Important APIs/Data Structures
- This file is intentionally small; its main API surface is the include-level contract it establishes for neighboring machine code.

## Control Flow
There is no runtime logic here; consumers include the file and the preprocessor substitutes its constants and declarations into their own execution paths.

## Dependencies
- include dependencies: "regs-irq-s3c64xx.h"

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
