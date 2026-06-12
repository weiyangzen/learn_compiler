# Research: sources/linux/drivers/gpu/drm/loongson/lsdc_irq.h

## Purpose
Declares Loongson display-controller IRQ handler functions.

## Important APIs/Data Structures
Exposes `ls7a1000_dc_irq_handler()` and `ls7a2000_dc_irq_handler()` returning `irqreturn_t`.

## Control Flow
No runtime control flow is present.

## Dependencies
Depends on Linux IRQ return types and central driver declarations through `lsdc_drv.h`.

## Integration Points
Used by chip descriptor tables so the main PCI driver can request the right handler for the detected controller.

## Risks
The header includes the central driver header, creating a circular-looking but guarded dependency; changes should preserve include guards.

## Test/Build Signals
Compile-time signal is KMS descriptor initialization with these handlers. Runtime signal is IRQ dispatch through the selected function.
