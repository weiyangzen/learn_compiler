# Research: sources/linux/drivers/usb/misc/lvstest.c

## Purpose
This file implements a Link Layer Validation System test helper for SuperSpeed root hubs. It exposes sysfs triggers that drive root-hub port link-state, reset, timeout, compliance, and descriptor-test operations for LVS hardware.

## Important APIs/data structures
`struct lvs_rh` stores the root-hub interface, whether an LVS device is connected, the port number, interrupt URB buffer, hub descriptor, polling URB, work item, and cached port status.

Important helpers include `create_lvs_device()`, `destroy_lvs_device()`, `lvs_rh_set_port_feature()`, `lvs_rh_clear_port_feature()`, sysfs store callbacks for each test action, `lvs_rh_work()`, `lvs_rh_irq()`, `lvs_rh_probe()`, and `lvs_rh_disconnect()`.

## Control flow
Probe binds only to SuperSpeed root hubs, finds the interrupt-in endpoint, reads the SS hub descriptor to learn port count, allocates an interrupt URB, initializes work, and submits the URB. The interrupt callback schedules work. The work function scans all root-hub ports, reads and clears change bits, tracks the port containing the LVS device, notifies the USB PHY on connect/disconnect, and resubmits the interrupt URB.

Sysfs store callbacks use the recorded port to set or clear hub port features. Some operations temporarily allocate a fake `usb_device` for the LVS port through HCD hooks so control requests such as GET_DESCRIPTOR can be issued as if a SuperSpeed device existed.

## Dependencies
The file depends on USB core, USB hub class request constants, HCD internals, USB PHY notifications, workqueues, sysfs attributes, platform headers, and root-hub interrupt polling.

## Integration points
The USB driver has no ID table and is intended to bind to a root-hub interface by driver matching. Sysfs attributes include `get_dev_desc`, `u1_timeout`, `u2_timeout`, `hot_reset`, `warm_reset`, `u3_entry`, `u3_exit`, and `enable_compliance`. It also integrates with the HCD driver's optional `enable_device` and `free_dev` hooks.

## Risks
This is test infrastructure that directly manipulates hub ports, so incorrect use can disrupt connected devices. It assumes a SuperSpeed root hub and rejects other hubs. `create_lvs_device()` fabricates a device object with selected fields, so behavior depends on HCD implementation details. Work and URB shutdown ordering is important; disconnect poisons the URB before flushing work because scheduled work may resubmit it.

## Test/build signals
Build signals include sysfs attribute groups and `module_usb_driver()`. Runtime signals include successful binding only on SS root hubs, interrupt URB polling, port connect/disconnect detection, sysfs test writes producing expected hub class requests, compliance mode entry, and clean disconnect without workqueue or URB use-after-free.
