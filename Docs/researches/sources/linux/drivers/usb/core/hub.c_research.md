# Research: sources/linux/drivers/usb/core/hub.c

## Purpose

`hub.c` is the USB core hub driver implementation. It binds to USB hub interfaces, creates per-port devices, powers ports, receives interrupt status notifications, enumerates and disconnects child devices, manages hub and port resets, and coordinates runtime/system power management. It also exports core helpers used by host-controller drivers and other USB core code for device state changes, port ownership, hub child lookup, device reset, LPM/LTM control, TT buffer cleanup, and root-hub power-loss recovery.

The file is both a USB class driver (`hub_driver`) and a central part of USB device lifecycle management. Root hubs and external hubs enter through the same driver model hooks, but root hubs have special interactions with HCD callbacks, PHY notifications, power budgets, and bus-level device number allocation.

## Important APIs and Data Structures

- `hub_driver`: USB driver with `probe`, `disconnect`, `suspend`, `resume`, `reset_resume`, `pre_reset`, `post_reset`, and `unlocked_ioctl` hooks. It matches USB hub device/interface class entries plus a small quirk table.
- `hub_wq`: freezable per-CPU workqueue used by `hub_event()` to handle hub interrupt URB reports and synthetic change events outside interrupt context.
- `struct usb_hub` and `struct usb_port`: defined in `hub.h` and heavily manipulated here. The hub owns the interrupt URB, descriptor/status buffers, event/change/wakeup bitmaps, TT state, port array, LED work, init/post-resume work, and quirk flags. Each port holds its child `usb_device`, port owner, runtime-PM status lock, Type-C connector, connection type, state mirror, over-current count, and LPM permits.
- Exported USB core APIs include `usb_hub_to_struct_hub()`, `usb_clear_port_feature()`, `usb_hub_port_status()`, `usb_hub_set_port_power()`, `usb_hub_clear_tt_buffer()`, `usb_remove_device()`, `usb_hub_claim_port()`, `usb_hub_release_port()`, `usb_device_is_owned()`, `usb_set_device_state()`, `usb_new_device()`, `usb_port_suspend()`, `usb_port_resume()`, `usb_root_hub_lost_power()`, `usb_disable_lpm()`, `usb_enable_lpm()`, `usb_disable_ltm()`, `usb_enable_ltm()`, `usb_port_disable()`, `hub_port_debounce()`, `usb_ep0_reinit()`, `usb_reset_device()`, `usb_queue_reset_device()`, `usb_hub_find_child()`, and `usb_hub_adjust_deviceremovable()`.
- Key synchronization primitives are `device_state_lock` for `usb_device->state` and child pointers, `usb_port_peer_mutex` for port creation/removal and peering-sensitive updates, `hcd->address0_mutex` for default-address enumeration, per-port `status_lock`, hub `status_mutex`, `irq_urb_lock`, `ehci_cf_port_reset_rwsem`, HCD `bandwidth_mutex`, and runtime PM barriers around ports and hub interfaces.
- Module parameters alter behavior: `blinkenlights`, `initial_descriptor_timeout`, `old_scheme_first`, and `use_both_schemes`.

## Control Flow

Hub binding starts in `hub_probe()`. It validates that the device has a single configuration/interface and one interrupt-IN endpoint, configures autosuspend policy, rejects overly deep topologies, allocates and initializes `struct usb_hub`, records quirk bits, stores driver data, and calls `hub_configure()`.

`hub_configure()` reads the hub descriptor, validates port count, calculates USB3 hub delay, allocates the `hub->ports` array, decodes power switching and over-current modes, initializes TT state, identifies port indicator support, calculates bus power budget, creates the interrupt URB, creates each `usb_port` device through `usb_hub_create_port_device()`, updates HCD hub metadata through `update_hub_device`, adjusts DeviceRemovable from platform data, then calls `hub_activate(HUB_INIT)`.

`hub_activate()` powers ports, handles USB3 hub depth and reset-resume HCD update paths, delays initial power-on in continuations (`hub_init_func2()` and `hub_init_func3()`), scans all ports for status/change bits, clears stale change features, decides whether debouncing is needed, submits the interrupt URB, starts indicator work when requested, and queues `hub_event()`. `hub_quiesce()` is the inverse for disconnect, suspend, and pre-reset: it prevents new IRQ resubmission, optionally disconnects children, kills the URB, cancels retries/LED work, and drains TT work.

Port change notification is interrupt-driven. `hub_irq()` decodes the interrupt bitmap into `hub->event_bits`, tracks repeated URB errors, schedules `hub_event()` through `kick_hub_wq()`, and resubmits the URB or schedules a retry timer. `hub_event()` locks and autoresumes the hub, resets the hub if repeated interrupt errors were latched, then for every changed port takes a runtime PM reference, barriers pending PM work, locks the port, and calls `port_event()`. It also handles hub-level local-power and over-current changes.

`port_event()` reads and clears port change flags, reports over-current counts and uevents, skips inactive or ignored ports, handles remote wakeups, performs USB3 warm-reset recovery for inactive/compliance states, and calls `hub_port_connect_change()` for logical or physical connection changes. `hub_port_connect_change()` tries to revalidate an already-connected device by descriptor comparison or remote wakeup; otherwise it drops the port lock and delegates to `hub_port_connect()`.

`hub_port_connect()` disconnects any previous child, debounces connection changes, handles empty/removed ports and port power restoration, then performs up to `PORT_INIT_TRIES` enumeration attempts. Each attempt allocates a `usb_device`, sets initial state/speed/power data, chooses a devnum, and calls `hub_port_init()` under `address0_mutex`. On success it rejects unsafe bus-powered hub chains, warns for full-speed devices that could run high-speed, installs `port_dev->child` under state/peer locks, and calls `usb_new_device()` to register the child. Midway through retry exhaustion it power-cycles the port.

`hub_port_init()` performs reset/address/descriptor setup. It chooses old/new enumeration scheme, resets the port, sets EP0 max packet assumptions, assigns TT information, optionally performs the Windows-style 64-byte descriptor read before SET_ADDRESS, assigns the address through HCD or control transfer, sets isoch delay, validates EP0 max packet, reads the full device descriptor, detects quirks and BOS/LPM support, sets SEL values, notifies HCD `update_device`, and sets USB2 LPM policy.

Disconnect and device registration are explicit lifecycle paths. `usb_new_device()` enables runtime PM, reads configs/strings/OTG descriptors through `usb_enumerate_device()`, announces and seeds randomness from descriptors, marks removable/fixed status, `device_add()`s the device, creates sysfs `port`/`device` links, takes a runtime PM reference on the port while a child exists, attaches Type-C metadata, and creates EP0 devices. `usb_disconnect()` marks devices not attached recursively, disables and unregisters children and endpoints, removes sysfs links, releases devnums and HCD resources, clears parent child pointers, and drops device references.

Power management is split between hub interface PM and per-device port PM. `hub_suspend()` verifies children are suspended, counts wakeup-enabled descendants, optionally configures USB3 remote wake masks, then quiesces the hub. `hub_resume()` and `hub_reset_resume()` reactivate and optionally report root-hub wake requests. `usb_port_suspend()` enables remote wake, disables USB2 LPM and USB3 LTM, moves the upstream port to suspend/U3 when required, updates device state, and drops child port usage references when persistence without wakeup permits. `usb_port_resume()` resumes the port, clears suspend/link-change bits, waits for persistent reconnects, decides normal resume vs reset-resume vs disconnect, calls `finish_port_resume()`, and re-enables LPM/LTM on success.

Reset support culminates in `usb_reset_device()`. It prevents nested resets, saves `memalloc_noio`, autoresumes the device, invokes interface driver `pre_reset` or forced unbind logic, locks the port, calls `usb_reset_and_verify_device()`, then invokes `post_reset` and rebinds marked interfaces when possible. `usb_reset_and_verify_device()` performs port reset/re-enumeration, compares descriptors/BOS/configs/serial data, restores configuration and altsettings, re-enables LPM/LTM, or triggers logical disconnect when identity/restoration fails.

USB3 LPM support computes MEL/PEL/SEL, sends SET_SEL, sets parent hub U1/U2 timeouts, enables/disables device-initiated U1/U2, and coordinates with HCD bandwidth policy. Stub implementations are compiled when `CONFIG_PM` is disabled.

## Dependencies

This file depends on Linux USB core headers and subsystems: USB device/config/interface APIs, control messaging, URBs, HCD driver callbacks, usbfs ioctl structures, runtime PM, sysfs/kobjects, workqueues, timers, Type-C attachment, PHY roothub notifications, onboard device platform creation, OTG/TPL helpers, quirk detection, endpoint device creation, and trace/kcov instrumentation. It includes local headers `hub.h`, `phy.h`, `otg_productlist.h`, and `trace.h`.

It assumes HCD callbacks may exist for hub updates, device addressing, endpoint bandwidth, root-hub wake port reporting, USB3 LPM timeout policy, port handover/relinquish, and hardware resource release. Many paths degrade when callbacks are absent, but address assignment, LPM, and reset-resume behavior are callback-sensitive.

## Integration Points

- Driver core: `usb_register()` in `usb_hub_init()` registers the hub class driver; `usb_hub_cleanup()` destroys the workqueue and deregisters it.
- USB device model: `usb_new_device()`, `device_add()`, `device_del()`, sysfs links, EP0 endpoint devices, removable metadata, authorization/deauthorization, and interface rebind during reset.
- HCDs: hub/device update callbacks, address allocation, reset, bandwidth allocation, LPM timeout policy, root hub wake reporting, port handover, and root-hub power-loss signaling.
- PM core: runtime PM references on hub interfaces and port devices, suspend/resume hooks, wakeup event reporting, USB-PERSIST reset-resume, and remote wakeup feature control.
- Userspace: `USBDEVFS_HUB_PORTINFO` ioctl, sysfs over-current notifications, device add/remove events, device state sysfs notification via port devices, and exported hub/port sysfs links.
- PHY/Type-C/onboard devices: root-hub connect/disconnect notifications, Type-C attach/detach on ports, and platform devices for onboard USB devices.
- USB transaction translators: `usb_hub_clear_tt_buffer()` lets HCDs queue CLEAR_TT_BUFFER work for split transaction recovery.

## Risks

- Enumeration is timing-sensitive. Reset delays, debounce windows, SET_ADDRESS ordering, old/new scheme selection, and EP0 max packet discovery exist to handle non-compliant devices; small changes can regress hardware compatibility.
- Concurrency is delicate. Device state, port child pointers, hub disconnect, runtime PM, workqueue events, and reset paths rely on specific lock ordering and reference balancing. Incorrect changes can cause use-after-free, missed disconnects, autosuspend imbalance, or deadlock.
- USB3 link-state handling is complex. Warm reset recovery, SS.Inactive disconnect detection, U1/U2 timeout programming, SET_SEL bounds, and LTM/LPM disable counts can break suspend/resume or throughput if mishandled.
- Reset-resume and USB-PERSIST intentionally preserve devices across lost power but can misidentify changed media or firmware; descriptor comparison reduces but does not eliminate that risk.
- Hub quirk handling is product-specific. Removing or broadening quirk behavior can affect boot/resume behavior for known problematic hubs.
- Error paths often must avoid blocking allocations or I/O recursion (`GFP_NOIO`, `memalloc_noio_save()`), especially around storage/network devices.

## Test and Build Signals

- Build coverage should include `CONFIG_PM=y` and `CONFIG_PM=n` to compile both full PM/LPM paths and stubs, plus `CONFIG_USB_OTG`, `CONFIG_ACPI`, `CONFIG_USB_ANNOUNCE_NEW_DEVICES`, and `CONFIG_USB_FEW_INIT_RETRIES` variants if relevant.
- Useful compile signals are `drivers/usb/core/hub.o` warnings/errors, especially missing prototypes from exported functions, lock annotations around `usb_lock_port()`, and conditional compilation around PM stubs.
- Runtime signals include successful hub probe logs, per-port device creation, clean device enumeration through `usb_new_device()`, expected disconnect logs, no runtime PM reference imbalance warnings, and no repeated `hub_irq` reset loops.
- Functional testing should cover root hub and external hub enumeration, hotplug/unplug, hub suspend/resume and reset-resume, USB2 low/full/high-speed devices, USB3/SuperSpeed Plus devices, over-current notification paths where hardware supports them, hub ioctl port info, device reset through `usb_reset_device()`/`usb_queue_reset_device()`, and TT clear behavior with FS/LS devices behind high-speed hubs.
