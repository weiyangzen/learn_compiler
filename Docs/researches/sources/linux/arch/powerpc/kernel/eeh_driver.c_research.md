# Research: sources/linux/arch/powerpc/kernel/eeh_driver.c

## Purpose
Drives the high-level EEH recovery state machine for a frozen PE: informing PCI drivers, disabling/enabling interrupts, choosing between in-place reset and hotplug-style recovery, handling permanent failure, and processing “special” PHB-wide errors.

## Important APIs/data structures
- `struct eeh_rmv_data`: tracks removed VFs/devices during reset-and-readd flows.
- Driver notification helpers: `eeh_report_error()`, `eeh_report_mmio_enabled()`, `eeh_report_reset()`, `eeh_report_resume()`, and `eeh_report_failure()`.
- Core recovery APIs: `eeh_pe_reset_and_recover()`, `eeh_handle_normal_event()`, and `eeh_handle_special_event()`.
- Utility helpers for IRQ state, channel state, device save/restore, slot presence, PE cleanup, and result aggregation.

## Control flow
- `eeh_handle_normal_event()` acquires PCI rescan protection, finds the bus, ignores empty hot-removed slots, updates freeze accounting, and notifies all affected drivers with `error_detected(IO frozen)`.
- Based on aggregate `pci_ers_result`, it either performs hotplug-style reset, MMIO/DMA thaw plus `mmio_enabled`, or a full reset followed by `slot_reset` and `resume`.
- Failures transition the PE to permanent removal, emit detailed logs, notify drivers of permanent failure, and remove/hot-unplug devices.
- `eeh_handle_special_event()` handles broader PHB/IOC errors by querying platform `next_error()`, marking PEs isolated, purging queued events, and either delegating to normal recovery or permanently failing affected PHBs.

## Dependencies
- Depends on EEH core APIs from `eeh.c`, PE-tree traversal from `eeh_pe.c`, async event generation from `eeh_event.c`, platform `eeh_ops`, PCI hotplug, and driver error-handler callbacks.

## Integration points
- This is the consumer of queued events produced by `eeh_event.c`.
- Invokes standard PCI error-recovery callbacks on individual drivers.
- Coordinates with PCI hotplug for complete device removal/re-enumeration when drivers are not EEH-aware.

## Risks
- The code mixes platform, PCI core, and driver callbacks under complex locking; ordering mistakes can deadlock or race with hotplug.
- The IRQ enable/disable asymmetry comment shows known fragility in legacy behavior.
- Recovery policy depends on accurate aggregation of `pci_ers_result`; a single wrong merge decision changes the whole reset strategy.

## Test/build signals
- Build signals include successful linkage against PCI hotplug and EEH symbols.
- Runtime signals are ordered kernel logs through the recovery phases, successful driver callback invocation, and device return to `pci_channel_io_normal` after recoverable freezes.
