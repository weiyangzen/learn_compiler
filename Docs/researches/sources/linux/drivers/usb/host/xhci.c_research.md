# Research: sources/linux/drivers/usb/host/xhci.c

## Purpose
`xhci.c` is the generic Linux xHCI host-controller driver core. It binds the USB HCD method table to xHCI lifecycle, DMA mapping, URB queueing, endpoint configuration, bandwidth accounting, device slot management, suspend/resume, and module initialization logic. Bus-specific glue such as PCI or platform drivers can use this file through `xhci_init_driver()` and `xhci_gen_setup()` while overriding selected operations.

## Important APIs/Data Structures
- Module parameters: `link_quirk` forces old Link TRB chain-bit behavior, and `quirks` injects default quirk bits into `struct xhci_hcd`.
- Register helpers: `xhci_portsc_writel()`, `xhci_portsc_readl()`, `xhci_handshake()`, `xhci_quiesce()`, `xhci_halt()`, `xhci_start()`, and `xhci_reset()` are the core hardware-state primitives.
- Interrupter helpers: `xhci_enable_interrupter()`, `xhci_disable_interrupter()`, and `xhci_set_interrupter_moderation()` program the primary or secondary event interrupter registers.
- HCD entry points: `xhci_run()`, `xhci_stop()`, `xhci_shutdown()`, `xhci_suspend()`, `xhci_resume()`, `xhci_alloc_dev()`, `xhci_drop_endpoint()`, `xhci_add_endpoint()`, `xhci_check_bandwidth()`, `xhci_reset_bandwidth()`, and `xhci_update_hub_device()` are exported or installed into the `hc_driver`.
- URB path: `xhci_map_urb_for_dma()` handles immediate-data and temporary-buffer quirks, while `xhci_urb_enqueue()` dispatches transfer setup to control, bulk, interrupt, or isochronous queue functions.
- Device/endpoint state uses `struct xhci_hcd`, `struct xhci_virt_device`, `struct xhci_virt_ep`, `struct xhci_command`, input/output xHCI contexts, endpoint rings, and bandwidth tables declared in `xhci.h`.
- `xhci_hc_driver` is the generic `struct hc_driver` table; `xhci_init_driver()` copies it and applies bus/platform overrides.

## Control Flow
- Setup starts in `xhci_gen_setup()`: cache capability registers, apply quirks, halt and reset the controller, choose DMA mask, initialize locks/work/completions, allocate xHCI memory, initialize command/event rings and root-hub metadata, then return to the bus-specific driver.
- Runtime start goes through `xhci_run()`. For the primary HCD it prepares moderation, optional NEC firmware command, debugfs/DbC, and may defer root-hub registration until the shared HCD starts. `xhci_run_finished()` enables interrupts, enables the primary interrupter, starts the controller, and marks the command ring running.
- Stop/shutdown paths quiesce or halt hardware, disable polling and interrupts, delete compliance recovery timers when needed, clean debug/DbC state, and free memory on normal stop.
- Suspend stops root-hub polling, disables wake bits if requested, halts the controller, clears the command ring, saves operational and interrupter registers, and asks the controller to save state. Resume either restores registers and restarts execution or performs a full reset/reinitialization when power or controller state was lost.
- URB enqueue validates device and endpoint state under `xhci->lock`, rejects halted/dying/transitioning endpoints, allocates per-URB TD metadata, and queues the transfer to ring-specific queue helpers. URB dequeue moves pending TDs to cancellation state, queues Stop Endpoint commands when needed, or gives the URB back when the ring/device is gone.
- Endpoint add/drop update input control context add/drop flags and allocate or clear endpoint rings. `xhci_check_bandwidth()` issues Configure Endpoint, installs new rings after success, and frees dropped rings; `xhci_reset_bandwidth()` discards staged changes.
- Device enumeration allocates a hardware slot with Enable Slot, creates `xhci_virt_device`, then `xhci_setup_device()` issues Address Device in address or context-only mode. Reset Device disables all non-control endpoints and rebuilds bandwidth/stream state.

## Dependencies
- Direct kernel headers include USB HCD/core, PCI, IOMMU, DMA mapping, module parameters, timers/work, DMI, and xHCI sideband support.
- Local dependencies are `xhci.h`, `xhci-trace.h`, `xhci-debugfs.h`, and `xhci-dbgcap.h`.
- The file calls xHCI memory/ring/context/root-hub helpers declared in `xhci.h` and implemented in sibling files such as memory, ring, hub, debugfs, trace, and debug-capability code.
- Quirk paths call PCI helper routines including `usb_asmedia_modifyflowcontrol()`, `usb_disable_xhci_ports()`, and AMD/NEC-specific support visible through included declarations.

## Integration Points
- The USB core reaches this code through `struct hc_driver` callbacks for lifecycle, URB management, device allocation, endpoint configuration, root-hub control, LPM policy, and bandwidth checks.
- PCI/platform xHCI drivers use `xhci_init_driver()` and `struct xhci_driver_overrides` to reuse the generic table while replacing reset/start/endpoint/bandwidth/hub-control behavior.
- Hardware integration is via memory-mapped capability, operational, runtime, doorbell, interrupter, DCBAA, command-ring, event-ring, and port registers.
- Debug and diagnostics integrate through tracepoints, debugfs creation/removal, xHCI debug capability, and exported helper symbols used by other xHCI modules.
- Root-hub integration separates USB2 and USB3 roothubs while sharing one controller-private `struct xhci_hcd`.

## Risks
- Hardware handshakes can time out or read all ones after removal; many paths must avoid touching registers once `XHCI_STATE_DYING`, `HALTED`, or `REMOVING` is set.
- Command completion is asynchronous and guarded by locks, completions, and timeout work; races in URB cancellation, Stop Endpoint, and Set Dequeue handling can corrupt rings or return URBs incorrectly.
- Bandwidth accounting is conservative and quirk-dependent; incorrect add/drop flag handling can reject valid configurations or overcommit host resources.
- Suspend/resume is fragile across controllers that lose state, mishandle save/restore, or preserve stale 64-bit register halves.
- The file contains many controller-specific quirks, so behavior changes can regress only certain vendors, revisions, or root-hub configurations.
- DMA handling has special cases for immediate data, SG TRB cache limits, temporary buffers, and mapping flags; mistakes can leak memory, copy stale data, or double-unmap.

## Test/Build Signals
- Compile coverage should include `CONFIG_USB_XHCI_HCD` with both primary and shared HCD paths, `CONFIG_PM` enabled and disabled, and controllers that use `xhci_init_driver()` overrides.
- Runtime signals include successful host reset/start, root-hub registration, interrupt delivery, device enumeration, URB traffic on control/bulk/interrupt/isochronous endpoints, and clean module unload.
- Stress cases should exercise URB unlink/cancel, endpoint alt-setting changes, bandwidth failures, device reset, suspend/resume with and without power loss, and controller removal while URBs are pending.
- `BUILD_BUG_ON()` checks in module init validate hardware-facing structure sizes for registers, contexts, TRBs, event-ring entries, and runtime register layout.
