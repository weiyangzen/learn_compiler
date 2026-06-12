# Research: sources/linux/drivers/irqchip/alphascale_asm9260-icoll.h

## Purpose
This header describes the Alphascale ASM9260 ICOLL interrupt-controller register layout and bit fields.

## Important APIs/data structures
It defines `ASM9260_NUM_IRQS`, register offsets for vector, level acknowledge, control, status, raw status, interrupt control, vector base, clear, and undefined vector registers. It also defines bit masks for software reset, clock gating, no nesting, ARM RSE mode, IRQ enable, interrupt priority, interrupt enable, soft IRQ, and per-interrupt clear bits.

## Control flow
The header contains no executable control flow. Its macros allow a controller implementation to initialize ICOLL, enable/disable interrupt lines, acknowledge levels, inspect raw/status bits, and clear pending sources.

## Dependencies
The visible dependency is `BIT()`, provided by common Linux bit-operation headers included by consumers. The file is protected by a standard include guard.

## Integration points
An ASM9260 interrupt-controller source can include this header to avoid duplicating register constants. It integrates with IRQ chip code by defining the hardware numbers and register encoding needed for irqdomain and irq_chip operations.

## Risks
Register constants are hardware ABI. Incorrect shifts or masks would break interrupt masking, priority, clearing, or controller reset. Because it is a header-only contract, consumers must pair it with correct MMIO ordering and IRQ-domain mapping.

## Test/build signals
Build signals come from sources that include this header compiling successfully. Runtime validation requires ASM9260 IRQ delivery, masking/unmasking, level acknowledgement, and pending-bit clearing on hardware or an accurate model.
