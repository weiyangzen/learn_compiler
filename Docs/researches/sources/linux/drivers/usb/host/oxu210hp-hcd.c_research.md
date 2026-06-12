# Research: sources/linux/drivers/usb/host/oxu210hp-hcd.c

## Purpose
`oxu210hp-hcd.c` implements a platform USB host controller driver for the Oxford OXU210HP. The controller is described as quasi-EHCI compatible, but the file carries its own EHCI-like register definitions, queue head/transfer descriptor management, schedule scanning, root-hub handling, interrupt dispatch, platform probe/remove glue, and module registration.

The driver creates two logical USB HCDs on one platform device: an OTG host instance and an SPH host instance. It performs top-level chip configuration, verifies the device ID, switches each core into host mode, and registers both HCDs with the USB core.

## Important APIs/Data Structures
- `struct oxu_info` stores the two `struct usb_hcd *` instances associated with the platform device.
- `struct oxu_hcd` is the private HCD state. It tracks OTG/SPH identity, EHCI capability/operation register pointers, on-chip descriptor memory, allocation bitmaps, async and periodic schedules, timers, root-hub port state, silicon workaround state, split bulk micro-URB state, and the cached EHCI command word.
- `struct oxu_onchip_mem` models the controller-local descriptor/data memory: data buffers, periodic frame list, QH pool, and QTD pool.
- `struct ehci_caps`, `struct ehci_regs`, `struct ehci_qtd`, and `struct ehci_qh` reproduce the EHCI hardware-visible structures used by this controller.
- `struct oxu_murb` wraps a cloned URB used to split large bulk transfers into 4096-byte chunks.
- `oxu_hc_driver` is the `struct hc_driver` exported to `usb_create_hcd()`. Its key callbacks are `oxu_irq`, `oxu_reset`, `oxu_run`, `oxu_stop`, `oxu_shutdown`, `oxu_urb_enqueue`, `oxu_urb_dequeue`, `oxu_endpoint_disable`, `oxu_get_frame`, `oxu_hub_status_data`, `oxu_hub_control`, `oxu_bus_suspend`, and `oxu_bus_resume`.
- Module parameters `log2_irq_thresh`, `park`, and `ignore_oc` tune EHCI interrupt latency, async park behavior, and overcurrent reporting.

## Control Flow
- Probe begins in `oxu_drv_probe()`: it rejects disabled USB, fetches the IRQ and memory resource, maps the BAR-like resource with `devm_platform_get_and_ioremap_resource()`, forces falling-edge IRQ type, allocates `struct oxu_info`, stores it as platform data, and calls `oxu_init()`.
- `oxu_init()` performs chip-wide setup through `oxu_configuration()`, checks `OXU_DEVICEID` in `oxu_verify_id()`, then calls `oxu_create()` twice: once for OTG and once for SPH. Each call configures the selected core's `OXU_USBMODE`, creates an HCD, fills resource fields, sets `oxu->is_otg`, and registers the HCD through `usb_add_hcd()`.
- `oxu_reset()` selects capability, operational, and on-chip memory offsets differently for OTG and SPH, initializes private lists/locks, caches `hcs_params`, sets the USB 2.0 release number, and calls `oxu_hcd_init()`.
- `oxu_hcd_init()` initializes the watchdog, descriptor pools, async head QH, periodic schedule, interrupt threshold, park setting, frame-list size bits, and cached command value.
- `oxu_run()` resets the EHCI core, writes the periodic and async list addresses, clears segment when 64-bit addressing is advertised, starts the controller, marks the root-hub configured, logs version data, and enables `INTR_MASK`.
- URB enqueue dispatches by pipe type in `__oxu_urb_enqueue()`: control and bulk go to the async schedule, interrupt goes to the periodic QH schedule, and isochronous returns `-ENOSYS` through stub submitters. `oxu_urb_enqueue()` additionally splits bulk URBs larger than 4096 bytes into `struct oxu_murb` chunks and only completes the original URB on the final chunk.
- Transfer construction allocates QTDs from controller-local pools, allocates bounce buffers with `oxu_buf_alloc()` when needed, fills hardware tokens and buffer pointers, links QTDs into QHs, then links QHs into either the async ring or periodic frame list.
- Interrupts enter `oxu_irq()`, which masks top-level chip interrupts, dispatches to `oxu210_hcd_irq()` for the matching OTG/SPH source bit, then restores the mask. `oxu210_hcd_irq()` clears EHCI status bits, schedules bottom-half work for completions and async advance, handles port-change wakeups, and treats halted fatal status as controller death.
- `ehci_work()` is the central completion engine. It handles completed async unlink reclamation, scans async and periodic schedules, calls URB giveback while temporarily dropping `oxu->lock`, and arms the watchdog when active schedules remain.
- Root-hub requests are handled in `oxu_hub_control()`, which maps USB hub features to EHCI port status register updates, handles reset/resume timing through `reset_done[]`, reports port speed, owns/clears change bits, and supports suspend/resume and power feature requests.
- Removal calls `usb_remove_hcd()` and `usb_put_hcd()` for both logical HCDs. Shutdown reuses remove, while the HCD `.shutdown` path halts the core and turns off all ports.

## Dependencies
- Linux USB HCD core APIs: `usb_create_hcd()`, `usb_add_hcd()`, `usb_remove_hcd()`, `usb_put_hcd()`, `usb_hcd_giveback_urb()`, `usb_hcd_poll_rh_status()`, `usb_hc_died()`, URB/endpoint helpers, root-hub PM helpers.
- Platform-driver APIs: `platform_get_irq()`, `devm_platform_get_and_ioremap_resource()`, `platform_set_drvdata()`, `platform_get_drvdata()`, and `module_platform_driver()`.
- MMIO and polling primitives: `readl()`, `writel()`, `readl_poll_timeout_atomic()` via the local `handshake()`, and OXU-specific `oxu_readl()`/`oxu_writel()`.
- Timers, jiffies, spinlocks, krefs, lists, endian helpers, and unaligned writes.
- The file is self-contained for EHCI data structures and does not include the generic EHCI HCD implementation.

## Integration Points
- Registered platform driver name is `"oxu210hp-hcd"`.
- The USB core enters through the `struct hc_driver` callbacks after `usb_add_hcd()`.
- The platform resource memory window must contain the top-level OXU registers, both core register blocks, and the on-chip descriptor/data memory regions implied by the offset constants used in `oxu_reset()`.
- `device_wakeup_enable()` is called for each created HCD, and root-hub suspend/resume callbacks integrate with USB runtime/system PM when `CONFIG_PM` is enabled.
- The top-level interrupt bits distinguish OTG and SPH interrupts before the EHCI-like handler reads per-core status.

## Risks
- Descriptor and data buffers come from fixed controller-local pools. Exhaustion returns `-ENOMEM` for normal QTD/QH paths, while large bulk splitting spins with `schedule()` until micro-URB and enqueue resources are available, which can delay callers under pressure.
- Isochronous transfers are not implemented and return `-ENOSYS`, despite the driver registering as a USB2 HCD.
- The file contains several inherited EHCI-style FIXME comments around periodic scheduling, FSTN/split behavior, port reset timing, babble handling, autosuspend, and endpoint-disable leak handling.
- The bulk micro-URB path clones URB structures and uses `complete == NULL` as an internal marker; this is subtle and tightly coupled to completion code.
- `oxu_buf_free()` and pool index calculations assume QTD buffers always point inside the expected on-chip memory layout.
- Platform suspend/resume callbacks for the platform driver are disabled with `#if 0`; only HCD bus suspend/resume paths are active under `CONFIG_PM`.
- Shutdown and remove both tear down HCDs; callers must not invoke duplicate paths unexpectedly because `oxu_drv_shutdown()` directly calls `oxu_drv_remove()`.

## Test/Build Signals
- Successful build requires the referenced OXU offset constants and helper allocation macros to be available in the same translation context or included headers. The file itself includes only common kernel headers, so unresolved symbols in this subset would surface at compile time.
- Expected runtime probe signals include `device ID ...`, `found device ...`, and `devices enabled and running`; failure paths log missing device ID, controller creation failure, IRQ type failure, or init failure.
- Functional signals are successful registration of two USB buses, interrupt-driven completion of control/bulk/interrupt URBs, root-hub port status changes, and absence of watchdog/fatal-controller messages.
- Known negative test signal: high-speed and split isochronous submissions should fail with `-ENOSYS` and log that iso support is missing.
