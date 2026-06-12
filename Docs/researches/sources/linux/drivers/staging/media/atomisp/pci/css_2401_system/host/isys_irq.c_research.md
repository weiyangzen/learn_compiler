# Research: sources/linux/drivers/staging/media/atomisp/pci/css_2401_system/host/isys_irq.c

## Purpose
Implements public ISP2401 input-system IRQ-controller enablement.

## Important APIs/Data Structures
Implements `isys_irqc_status_enable()`, programming mask, clear, and enable registers using values from `isys_irq_global.h`.

## Control Flow
Validates IRQ controller id, writes mask value, clears pending status, and writes enable value.

## Dependencies
Depends on `system_local.h`, `device_access.h`, `assert_support.h`, `ia_css_debug.h`, `isys_irq.h`, and conditionally `isys_irq_private.h`.

## Integration Points
Used during input-system interrupt setup before streaming or status collection.

## Risks
The helper enables all 16 bits (`0xFFFF`); if hardware has reserved or platform-specific bits, this can be too broad. Id validation is assertion-based.

## Test/Build Signals
Build verifies public/private IRQ declarations. Runtime signal is expected ISYS interrupt reporting without stale pending status.
