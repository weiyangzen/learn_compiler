# Research: sources/linux/arch/mips/include/asm/txx9irq.h

## Purpose
Provides shared interrupt-numbering constants and helper prototypes for the TXx9 interrupt controller family. It is the bridge between generic IRQ code and TXx9-specific vector layout.

## Important APIs/Data Structures
Callable surface: `txx9_irq_init`, `txx9_irq`, `txx9_irq_set_pri`. Prominent macros/constants: `TXX9_IRQ_BASE`, `TXx9_MAX_IR`.

## Control Flow
No runtime logic here; implementations elsewhere initialize the controller and derive IRQ numbers using the constants declared here.

## Dependencies
Direct dependencies: `irq.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by TXx9 SoC headers and board IRQ setup code, including TX4927/TX4938 chip descriptions.

## Risks
Wrong base/vector math distorts all downstream IRQ mappings and is hard to diagnose because every device appears offset.

## Test/Build Signals
Build behavior depends on `CONFIG_IRQ_MIPS_CPU`, `CONFIG_I8259`. Extern or inline entry points exposed here include `txx9_irq_init`, `txx9_irq`, `txx9_irq_set_pri`.
