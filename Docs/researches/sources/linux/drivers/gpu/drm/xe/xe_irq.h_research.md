# Research: sources/linux/drivers/gpu/drm/xe/xe_irq.h

## Purpose
`xe_irq.h` declares the Xe interrupt lifecycle and MSI-X allocation API used by device, GT, and subsystem code.

## Important APIs/Data Structures
The header defines `XE_IRQ_DEFAULT_MSIX` as the reserved default MSI-X vector index. It declares initialization, installation, suspend, resume, hardware-engine enable, dynamic/static MSI-X request, and MSI-X free functions.

## Control Flow
Callers first run `xe_irq_init()` during early device setup, then `xe_irq_install()` once hardware and dependent subsystems are ready. Runtime PM calls `xe_irq_suspend()` and `xe_irq_resume()`. Subsystems needing dedicated MSI-X vectors call `xe_irq_msix_request_irq()` and release with `xe_irq_msix_free_irq()`.

## Dependencies
The header includes `<linux/interrupt.h>` for `irq_handler_t` and forward-declares `xe_device`, `xe_tile`, and `xe_gt`.

## Integration Points
The implementation integrates with PCI MSI/MSI-X setup, engine interrupt masks, memory-based interrupts, display interrupts, and SR-IOV VF interrupt flows.

## Risks
MSI-X callers must coordinate static versus dynamic vector allocation using the `dynamic_msix` argument and `msix` pointer. The default vector constant is part of the implementation's static vector layout and should not be changed without updating `xe_irq.c`.

## Test/Build Signals
Consumers should compile with this header regardless of whether MSI-X is available at runtime. Runtime success is observable through successful `xe_irq_install()` and working subsystem interrupt dispatch.
