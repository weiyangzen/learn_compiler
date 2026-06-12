# Research: sources/linux/drivers/usb/host/ehci-hcd.c

## Purpose
This file is the core Linux EHCI host-controller driver. It defines the generic `hc_driver` operations for USB 2.0 EHCI controllers, coordinates controller reset/start/stop/shutdown, dispatches interrupts and URBs, manages endpoint teardown/reset, integrates PM helpers, and includes the EHCI submodules that implement debug, hub, memory, queue, schedule, timer, and sysfs behavior.

## Important APIs and Data Structures
- `ehci_hc_driver` is the generic `struct hc_driver` copied by platform and PCI wrappers.
- `ehci_init_driver(struct hc_driver *drv, const struct ehci_driver_overrides *over)` exports the standard EHCI driver table plus reset/port-power/private-size overrides.
- Exported generic helpers include `ehci_handshake()`, `ehci_reset()`, `ehci_setup()`, `ehci_suspend()`, and `ehci_resume()`.
- Module parameters `log2_irq_thresh`, `park`, and `ignore_oc` tune interrupt latency, async park behavior, and overcurrent handling.
- `struct ehci_hcd` is the central private state object, with fields for caps/regs, command shadow, root-hub state, schedule lists, hrtimer state, quirks, and PM bitmaps.

## Control Flow
- Module init checks `usb_disabled()`, creates a debugfs root when enabled, and registers platform drivers that are included directly for selected architectures.
- `ehci_setup()` computes operational-register base from capability length, caches `hcs_params`, initializes software/DMA memory via `ehci_init()`, halts the controller, and performs hardware reset.
- `ehci_init()` initializes locks, hrtimer, schedule lists, periodic size, memory pools, async QH head, command shadow, interrupt threshold, park mode, and scatter-gather capacity.
- `ehci_run()` programs frame-list and async-head addresses, starts the controller, sets configured flag under reset coordination, waits for hardware to run, enables interrupts, and creates debug/sysfs files.
- `ehci_irq()` reads and clears interrupt status, handles normal/error completions, async-advance completion, port-change wakeups, fatal errors, controller death, and dispatches bottom-half schedule scanning through `ehci_work()`.
- `ehci_urb_enqueue()` routes control/bulk to async QHs, interrupt to periodic interrupt scheduling, and isochronous URBs to ITD/SITD submit paths.
- `ehci_urb_dequeue()`, `ehci_endpoint_disable()`, and `ehci_endpoint_reset()` coordinate unlinking active QHs and cleaning endpoint private state.
- `ehci_stop()` and `ehci_shutdown()` quiesce or silence the controller, disable timers/IRQs/DMA, remove debug/sysfs state, and clean memory.

## Dependencies
- Includes Linux USB HCD, PCI, DMA, debugfs, interrupt, hrtimer, module, and platform-device facilities.
- Includes `ehci.h` for EHCI structures/register definitions and `pci-quirks.h` for PCI-specific helpers.
- Directly includes `ehci-dbg.c`, `ehci-timer.c`, `ehci-hub.c`, `ehci-mem.c`, `ehci-q.c`, `ehci-sched.c`, and `ehci-sysfs.c`, so those files share static scope with this file.
- Conditionally includes platform drivers such as `ehci-sh.c`, `ehci-ps3.c`, `ehci-ppc-of.c`, `ehci-xilinx-of.c`, and `ehci-grlib.c`.

## Integration Points
- PCI/platform/SoC wrappers call `ehci_init_driver()` or define compatible `hc_driver` tables to reuse these generic operations.
- The USB core calls `hc_driver` methods for HCD lifecycle, URB submission/dequeue, endpoint operations, frame-number queries, root-hub operations, and device cleanup.
- `ehci-hub.c` functions are wired into root-hub callbacks; `ehci-mem.c` supports setup/stop; `ehci-dbg.c` supports diagnostics; queue/schedule files implement transfer execution.
- Platform wrappers can override reset and port power, add private data, and set EHCI quirk flags before generic setup/run behavior.
- The module-level `platform_drivers[]` registration supports platform drivers compiled by source inclusion rather than separate objects.

## Risks
- This file is timing- and lock-sensitive: controller reset, halt, hrtimer events, interrupt handling, hub polling, and schedule scanning all interact through `ehci->lock` and state flags.
- Register reads can return all ones after hardware removal; helper paths must treat that as `-ENODEV` and avoid further unsafe access.
- Included C files mean local static function names, prototypes, and ordering are tightly coupled; refactors can break compile-unit assumptions.
- Fatal-error handling must stop DMA/IRQs and notify the USB core without racing completions.
- Endpoint disable waits for unlink completion and can sleep/retry; callers must have already stopped new submissions.
- PM resume distinguishes retained power from lost power by `configured_flag`; wrong detection can either skip needed reset or unnecessarily lose device state.

## Test and Build Signals
- Build coverage comes from `CONFIG_USB_EHCI_HCD`; additional code paths depend on PCI, PM, dynamic debug, platform-driver configs, and USB HCD test mode.
- Startup logs should show EHCI version and USB 2.0 start; failures include controller refusing to start, reset handshake timeouts, and memory init failures.
- Transfer tests should cover control, bulk, interrupt, high-speed isochronous, and split isochronous URBs.
- Stress tests should include URB dequeue, endpoint reset, controller remove while busy, remote wakeup, fatal-error injection, and no-interrupt watchdog recovery.
- PM tests should validate both preserved-power resume and forced reset/lost-power resume.
