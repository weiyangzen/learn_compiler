# Research: sources/linux/drivers/usb/isp1760/isp1760-hcd.c

## Purpose
Implements the ISP1760/ISP1763 USB host controller driver. It presents an EHCI-like HCD to the USB core while managing Philips/NXP proprietary PTD slots, on-chip payload memory, interrupt handling, root hub control, and transfer scheduling.

## Important APIs/Data Structures
The USB core entry point is `isp1760_hc_driver`, with callbacks for reset/start/stop/shutdown, URB enqueue/dequeue, endpoint disable, frame number, hub status/control, and TT-clear completion. `struct isp1760_qtd` represents packetized URB fragments; `struct isp1760_qh` represents endpoint queues; `struct ptd` models hardware transfer descriptors; `struct isp1760_slotinfo` maps PTD slots to active QTD/QH pairs. Public registration APIs are `isp1760_hcd_register()`, `isp1760_hcd_unregister()`, `isp1760_init_kmem_once()`, and `isp1760_deinit_kmem_cache()`.

## Control Flow
Registration creates a USB HCD, stores the private pointer, allocates ATL/INT slot arrays, initializes the chip memory pool, and calls `usb_add_hcd()`. Reset validates the scratch register, clears buffers and skip maps, resets the EHCI command state, performs ATX reset, and initializes private queues. Start enables interrupts, run/config flags, PTD masks, buffer fill bits, and the ISP1760 errata timer. URB enqueue packetizes control/bulk/interrupt URBs into QTDs, links them to a QH, and calls `schedule_ptds()`. Scheduling collects completed QTDs, gives back complete URBs outside the lock, then starts control, interrupt, and bulk QTDs into free PTD slots. IRQ handling reads/clears interrupt status, merges done maps, reads completed PTDs, updates QTD status, retries/reloads or retires failed transfers, and schedules more work.

## Dependencies
Depends on the USB HCD core, EHCI root-hub conventions, regmap fields from core setup, MMIO accessors, kmem caches, spinlocks, timers, cache flushing, unaligned helpers, and hub TT cleanup APIs. It also depends on chip-specific memory layouts supplied by `isp1760-core.c`.

## Integration Points
Registered by `isp1760_register()` when `CONFIG_USB_ISP1760_HCD` is enabled. It uses fields and register offsets from `isp1760-regs.h` and helpers from `isp1760-core.h`. The USB core calls its HCD callbacks for normal host-controller operation, while the root hub callbacks expose port power/reset/status to hub code.

## Risks
Isochronous transfers are explicitly unsupported. PTD slot state, skip/done maps, and QTD status transitions are delicate and protected by `priv->lock`. The global errata timer stores one `usb_hcd *`, which assumes one active timer context. The memory allocator is simple first-fit over fixed chip blocks and can stall scheduling when no block fits a QTD. Register access differs substantially for ISP1763 versus ISP1760/1761, making variant checks high risk.

## Test/Build Signals
Build signals include HCD callback signature compatibility and kmem-cache creation. Runtime signals include scratch-test failures, chip ID/revision start logs, root hub port reset/connect messages, URB completion/status behavior, isochronous `-EPIPE`, PTD error debug logs, and stable teardown through `usb_remove_hcd()`.
