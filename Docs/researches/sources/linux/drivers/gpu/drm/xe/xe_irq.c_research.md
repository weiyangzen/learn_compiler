# Research: sources/linux/drivers/gpu/drm/xe/xe_irq.c

## Purpose
`xe_irq.c` owns top-level Xe interrupt initialization, installation, reset, suspend/resume, dispatch, and MSI/MSI-X vector management. It routes display, GuC, GSC, PXP, I2C, MERT, hardware-engine, hardware-error, and memory-based interrupt events to their subsystem handlers.

## Important APIs/Data Structures
Public APIs are `xe_irq_init()`, `xe_irq_install()`, `xe_irq_suspend()`, `xe_irq_resume()`, `xe_irq_enable_hwe()`, `xe_irq_msix_request_irq()`, and `xe_irq_msix_free_irq()`. Internal dispatch uses `xe->irq.lock`, `xe->irq.enabled`, and `xe->irq.msix.indexes`.

Important handlers include `xelp_irq_handler()` for pre-DG1-style platforms, `dg1_irq_handler()` for tile-master platforms, `vf_mem_irq_handler()` for SR-IOV VFs using memory interrupts, and `xe_irq_msix_default_hwe_handler()` for MSI-X engine events.

## Control Flow
`xe_irq_init()` initializes the spinlock and detects MSI-X vector count. `xe_irq_install()` initializes hardware-error tracking, resets IRQ state, allocates PCI vectors, requests MSI or MSI-X IRQs, marks interrupts enabled, runs postinstall programming, and registers managed uninstall.

In legacy paths, the handler disables top-level interrupts, samples master bits, dispatches GT engine identity records, display, misc, and platform-specific sideband events, then reenables interrupts. DG1-style dispatch iterates tiles from the master tile register. VF memory interrupts bypass MMIO engine identity and call `xe_memirq_handler()` per tile. MSI-X reserves static vectors for GuC-to-host and default HWE handling, while dynamic vectors can be allocated through xarray-backed APIs.

## Dependencies
The file depends on Linux IRQ and PCI vector APIs, DRM managed actions, and Xe subsystems for display, GuC, GSC proxy, hardware engines, hardware errors, I2C, memory IRQs, MERT, MMIO, PXP, SR-IOV, and tile iteration. Register dependencies come from `regs/xe_irq_regs.h`.

## Integration Points
GT initialization calls `xe_irq_enable_hwe()` after engine setup. Display, I2C, MERT, PXP, GSC, GuC, and memirq modules plug into this file through reset, postinstall, and handler callbacks. Power management calls suspend/resume to quiesce and restore interrupt delivery.

## Risks
Interrupt ordering is delicate: lower-level units are masked/acked before top-level registers are reset, and top-level bits are reset last to avoid relatching. The handler must ignore all-ones MMIO reads during PCIe DPC containment. Engine identity polling uses a bounded spin and can drop events if hardware never marks data valid. MSI-X vector allocation must release xarray entries and IRQs together.

## Test/Build Signals
Build signals are successful linkage of all subsystem handlers and PCI IRQ APIs. Runtime signals include successful `pci_alloc_irq_vectors()`, successful `request_irq()` calls, no warnings from `assert_iir_is_zero()`, engine interrupts reaching `xe_hw_engine_handle_irq()`, and clean suspend/resume with no spurious IRQs after `xe_irq_reset()`.
