# Research: sources/linux/include/linux/dma/amd_xdma.h

## Purpose
This header declares AMD XDMA helper APIs for user interrupt management on a platform device.

## Important APIs/Data Structures
The APIs are `xdma_enable_user_irq()`, `xdma_disable_user_irq()`, and `xdma_get_user_irq()`. They operate on a `struct platform_device` and identify user interrupts by number or index.

## Control Flow
A consumer obtains the IRQ number with `xdma_get_user_irq()`, enables a selected user IRQ before use, and disables it during teardown or when notifications are no longer needed.

## Dependencies
It depends on platform devices and the AMD XDMA driver implementation that owns the interrupt routing.

## Integration Points
The header is a small cross-driver contract for platform functions layered on top of XDMA hardware support.

## Risks
IRQ indexes must be validated by the implementation. Callers need balanced enable/disable handling to avoid lost interrupts or interrupt storms after teardown.

## Test/Build Signals
Signals include XDMA consumer builds, valid and invalid IRQ index handling, interrupt delivery after enable, and quiet teardown after disable.
