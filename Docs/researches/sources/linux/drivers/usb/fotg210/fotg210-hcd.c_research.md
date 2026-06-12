# Research: sources/linux/drivers/usb/fotg210/fotg210-hcd.c

## Purpose

`fotg210-hcd.c` implements the host-controller-driver half of the Faraday FOTG210 USB OTG block. It is an EHCI-like USB 2.0 host controller driver wired into the Linux USB HCD core through `struct hc_driver`. The file owns host-mode controller initialization, reset, root-hub emulation, interrupt handling, URB enqueue/dequeue, queue-head/transfer-descriptor management, periodic and isochronous scheduling, debugfs/sysfs inspection, and platform probe/remove entry points exported to the shared FOTG210 integration layer.

The implementation is adapted from the generic EHCI driver but is specialized for a single-root-port FOTG210 controller with shared host/device/OTG registers. It relies on the shared `struct fotg210` passed from the parent platform driver and on host-side register definitions and descriptor structures from `fotg210-hcd.h`.

## Important APIs and Data Structures

The public entry points are `fotg210_hcd_probe()`, `fotg210_hcd_remove()`, `fotg210_hcd_init()`, and `fotg210_hcd_cleanup()`. These are declared in `fotg210.h` and are compiled as real functions only when `CONFIG_USB_FOTG210_HCD` is enabled.

The USB core integration is `fotg210_fotg210_hc_driver`. It provides HCD callbacks for `.reset`, `.start`, `.stop`, `.shutdown`, `.irq`, `.urb_enqueue`, `.urb_dequeue`, `.endpoint_disable`, `.endpoint_reset`, `.get_frame_number`, `.hub_status_data`, `.hub_control`, and TT-buffer completion. These callbacks are the main integration contract with `drivers/usb/core`.

The central runtime object is `struct fotg210_hcd`, allocated in `usb_hcd.hcd_priv`. The file uses `hcd_to_fotg210()` and `fotg210_to_hcd()` to move between USB core and driver-private state. The driver manipulates `struct fotg210_qh`, `struct fotg210_qtd`, `struct fotg210_itd`, `struct fotg210_iso_stream`, `struct fotg210_iso_sched`, and `union fotg210_shadow` from the header.

Key internal APIs include:

- `fotg210_setup()`, `hcd_fotg210_init()`, and `fotg210_run()` for controller bring-up.
- `fotg210_halt()`, `fotg210_reset()`, `fotg210_quiesce()`, `fotg210_stop()`, and `fotg210_shutdown()` for controller stop/reset paths.
- `qh_urb_transaction()`, `qh_make()`, `qh_append_tds()`, `submit_async()`, and `intr_submit()` for control, bulk, and interrupt URBs.
- `itd_submit()`, `iso_stream_find()`, `iso_stream_schedule()`, `itd_link_urb()`, and `scan_isoc()` for high-speed isochronous URBs.
- `qh_completions()`, `fotg210_urb_done()`, `scan_async()`, `scan_intr()`, and `fotg210_work()` for completion scanning and giveback.
- `fotg210_hub_status_data()` and `fotg210_hub_control()` for root-hub emulation.

Module parameters `log2_irq_thresh`, `park`, and `hird` tune interrupt latency, async park behavior, and host-initiated resume duration. `FOTG210_STATS` enables per-controller counters for IRQ and URB activity.

## Control Flow

Probe starts in `fotg210_hcd_probe()`. It rejects disabled USB, obtains the platform IRQ, creates a `usb_hcd`, marks the root hub as having a transaction translator, binds `hcd->regs` to `fotg->base`, caches the resource range, stores the shared `struct fotg210`, sets `fotg210->caps`, and calls `fotg210_setup()`. `fotg210_setup()` computes the operational register base from the capability length, caches `hcs_params`, initializes HCD data and DMA pools through `hcd_fotg210_init()`, halts the controller, and performs a hardware reset. `fotg210_init()` then masks device/OTG interrupts and requests A-bus host ownership before `usb_add_hcd()` registers the host controller and starts normal USB enumeration.

Controller start is handled by `fotg210_run()`. It writes the periodic frame-list DMA base and async QH DMA base, sets `CMD_RUN`, transitions the root-hub state to running, waits briefly under `ehci_cf_port_reset_rwsem`, enables interrupts with `INTR_MASK`, and creates debugfs/sysfs files. Stop and shutdown disable hrtimer events, quiesce schedules, halt/reset the controller, remove debug/sysfs files, recycle cached iTDs, and destroy DMA pools.

URB submission enters `fotg210_urb_enqueue()`. Control and bulk URBs are transformed into qTD lists by `qh_urb_transaction()` and submitted via the async schedule. Interrupt URBs use the same QH/qTD machinery but enter `intr_submit()`, which schedules a QH in the periodic table with bandwidth checks. Isochronous URBs enter `itd_submit()`, where the driver creates or reuses an `iso_stream`, allocates iTDs, finds a periodic slot, patches iTD hardware fields, and links them into the periodic schedule.

Completion work is interrupt-driven and timer-assisted. `fotg210_irq()` reads and acknowledges USBSTS, handles normal/error completions by calling `fotg210_work()`, handles async-advance interrupts with `end_unlink_async()`, polls root-hub port changes, and handles fatal controller death. `fotg210_work()` scans async QHs, interrupt QHs, and isochronous iTDs while guarding against reentrant scans. URB giveback drops the controller lock around `usb_hcd_giveback_urb()`, so many paths track `needs_rescan` and `qh_scan_next` to survive callback reentry.

Async unlinking uses `single_unlink_async()`, `start_iaa_cycle()`, and `end_unlink_async()`. The driver removes QHs from the async ring, rings the IAAD doorbell, waits for STS_IAA or a watchdog event, then completes or relinks QHs. Interrupt unlinking uses `start_unlink_intr()` and an hrtimer delay before `end_unlink_intr()` because the EHCI model gives no immediate async-advance signal for periodic QHs.

Root-hub requests flow through `fotg210_hub_control()`. It synthesizes hub descriptors, reports port connect/enable/suspend/reset/overcurrent state, clears write-one-to-clear port bits, initiates port reset and suspend/resume, and drives test mode by quiescing and halting the controller before setting the selector bits.

## Dependencies

The file depends on Linux USB HCD APIs (`usb_create_hcd`, `usb_add_hcd`, `usb_remove_hcd`, `usb_hcd_link_urb_to_ep`, `usb_hcd_giveback_urb`, root-hub polling, TT-buffer clearing), DMA pool/coherent allocation APIs, hrtimers, debugfs, sysfs device attributes, platform-device IRQ/resource APIs, and low-level MMIO helpers.

It includes `fotg210.h` for the shared FOTG210 parent object and exported HCD declarations, and includes `fotg210-hcd.h` for host register maps, descriptor layouts, endian helpers, and private state. It shares the same MMIO base and interrupt with the broader FOTG210 block and must coordinate with gadget/OTG interrupt masks through the global mask register.

## Integration Points

At the platform level, the parent FOTG210 driver calls `fotg210_hcd_probe()` and `fotg210_hcd_remove()` when host mode is enabled. At the module/subsystem level, `fotg210_hcd_init()` creates `debugfs/usb/fotg210` and `fotg210_hcd_cleanup()` removes it. The host driver registers as a normal USB 2.0 HCD, exposing a virtual root hub to the USB core.

Runtime integration with usbcore happens through the `hc_driver` callbacks. Gadget-mode integration is indirect: the HCD initialization masks device and OTG interrupt sources with `GMIR_MDEV_INT | GMIR_MOTG_INT` and requests host bus ownership through `OTGCSR_A_BUS_REQ`, so role switching depends on the parent driver invoking only the active side or sequencing the two sides carefully.

Diagnostics integrate through debugfs files named from the HCD bus name (`async`, `periodic`, `registers`) and a sysfs attribute `uframe_periodic_max` on the controller device. The debugfs content walks live QH/qTD/iTD state while holding the controller lock.

## Risks

The driver is highly timing-sensitive. It updates hardware-visible QH/qTD/iTD memory while coordinating with DMA and uses `wmb()`/`rmb()` barriers to avoid races. Incorrect ordering can corrupt transfer descriptors or point hardware at freed memory.

Several paths intentionally drop `fotg210->lock` during completion callbacks. This requires careful rescan logic and makes endpoint disable, dequeue, and scan paths sensitive to reentrancy. Bugs here can leak QHs, double-complete URBs, or leave schedules wedged.

Isochronous support depends on periodic bandwidth accounting and on assumptions about iTD reuse latency. The comments note silicon issues if completed descriptors are recycled too quickly. The scheduler also rejects overly long URBs and has conservative slop limits, so streaming workloads can fail under high latency or deep queueing.

The root hub supports one port and has simplified companion-controller handoff. Bus suspend/resume callbacks are defined as `NULL`; suspend semantics are mostly per-port through hub control and interrupt handling.

DMA address handling writes only 32-bit frame-list and async-list addresses and comments that the segment register constrains descriptor locations. Any platform with wider DMA addressing must satisfy the assumptions made by the HCD and DMA masks.

Some error paths use `BUG()` or warning-only behavior, especially around unexpected QH state and endpoint disable with live TDs. These are acceptable for low-level kernel driver invariants but raise crash risk if state corruption occurs.

## Test and Build Signals

Build coverage requires `CONFIG_USB_FOTG210_HCD` and the parent FOTG210 platform driver. Compile-time signals include successful inclusion of `fotg210-hcd.h`, USB HCD core APIs, DMA pool APIs, hrtimer APIs, debugfs, and sysfs device attributes.

Runtime bring-up signals include `fotg210_hcd_init()` debug output for descriptor block sizes, `fotg210_run()` logging `USB 2.0 started, EHCI ...`, successful `usb_add_hcd()`, root-hub enumeration, and `debugfs`/`uframe_periodic_max` file creation.

Functional test signals should cover control/bulk transfers, interrupt endpoints, high-speed isochronous transfers, endpoint halt/clear-halt, URB dequeue, root-hub port reset/suspend/resume, controller removal, and fatal/IAA watchdog paths. Hardware-backed tests are necessary because most behavior depends on MMIO, DMA, IRQ timing, and USB bus state.
