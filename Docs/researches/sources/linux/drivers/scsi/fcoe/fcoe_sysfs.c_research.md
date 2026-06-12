# Research: sources/linux/drivers/scsi/fcoe/fcoe_sysfs.c

## Purpose

`fcoe_sysfs.c` implements the libfcoe sysfs bus, controller devices, and FCF devices. It exposes controller configuration and status attributes, Link Error Status Block counters, FCF attributes, controller create/destroy bus attributes, workqueue helpers, FCF dev-loss behavior, and device lifetime management.

## Important APIs/Data Structures

- Global IDs `ctlr_num` and `fcf_num` allocate names `ctlr_N` and `fcf_N`.
- Module parameter `fcf_dev_loss_tmo` sets the default seconds before a disconnected FCF is removed.
- Attribute helpers generate show/store functions for controller fields, FCF fields, enum names, private fields, and lower-driver-updated fields.
- Important controller attributes include `mode`, `enabled`, `fip_vlan_responder`, `r_a_tov`, `e_d_tov`, `fcf_dev_loss_tmo`, and `lesb/*`.
- Important FCF attributes include fabric/switch names, FC-MAP, VFID, MAC, priority, FKA period, state, selected flag, VLAN ID, and dev-loss timeout.
- Exported APIs are `fcoe_ctlr_device_add()`, `fcoe_ctlr_device_delete()`, `fcoe_fcf_device_add()`, `fcoe_fcf_device_delete()`, `fcoe_sysfs_setup()`, and `fcoe_sysfs_teardown()`.

## Control Flow

`fcoe_sysfs_setup()` initializes ID counters and registers the `fcoe` bus. The bus exposes write-only `ctlr_create` and `ctlr_destroy` attributes that delegate to transport-layer store handlers. `fcoe_ctlr_device_add()` allocates a controller device plus private low-level-driver space, initializes defaults, creates ordered controller and devloss workqueues, names and registers the device, and attaches attribute groups. Deletion marks attached FCFs deleted, queues their deletion work, flushes controller work, destroys workqueues, and unregisters the device.

FCF addition expects the controller lock held. It matches existing FCF devices by switch/fabric/FC-MAP/MAC; a disconnected match is reconnected and devloss work is canceled, while a new device is allocated, populated from the temporary FCF, registered, marked connected, and linked to the controller's FCF list. FCF deletion changes connected FCFs to disconnected, clears private linkage, and queues delayed devloss work. When devloss expires, `fip_timeout_deleted_fcf()` removes the FCF from the list, marks it deleted, and queues final `device_unregister()`.

Store paths validate state before applying changes: mode cannot change while enabled, R_A_TOV/E_D_TOV cannot change while enabled, FCF dev-loss timeout rejects deleted/disconnected/unknown FCFs, and enabled toggles call the lower-driver template.

## Dependencies

The file depends on kernel device/bus/sysfs infrastructure, workqueues, delayed work, mutexes, atomic counters, string parsing, Ethernet address formatting, and the public fcoe sysfs/libfcoe data structures and function templates. It calls transport store functions for bus-level create/destroy.

## Integration Points

- The software FCoE driver passes `fcoe_sysfs_templ` to `fcoe_ctlr_device_add()` and implements callbacks for mode, enabled state, LESB, selected FCF, and VLAN ID.
- `fcoe_ctlr.c` calls FCF add/delete helpers when FIP advertisements appear or age out.
- The transport layer supplies `fcoe_ctlr_create_store()` and `fcoe_ctlr_destroy_store()` used by bus attributes.
- Sysfs object private areas bridge generic `fcoe_ctlr_device`/`fcoe_fcf_device` objects to low-level `struct fcoe_ctlr` and `struct fcoe_fcf` state.

## Risks

- Device lifetime spans kobject references, workqueues, delayed devloss work, controller locks, and low-level private pointers; ordering errors could use freed FCF/controller state.
- Some FCF private cleanup is explicitly left to low-level drivers before controller deletion.
- Store functions update controller-visible state before calling lower-driver callbacks in some cases; callback failure may leave state transitions visible.
- Attribute generation macros obscure which callbacks can sleep or take locks, so lock assumptions must be preserved by new attributes.
- Devloss timeout is seconds multiplied by `HZ`; large accepted values can create very long delayed work.

## Test/Build Signals

- Build coverage should verify generated attribute symbols, bus attribute signatures, and exported sysfs helper prototypes.
- Runtime signals include `/sys/bus/fcoe`, controller create/destroy writes, `ctlr_N` and `fcf_N` device registration, readable LESB and FCF attributes, mode/enabled transitions, and devloss expiration removing disconnected FCF devices.
- Teardown tests should unload while FCF devloss work is pending and confirm workqueues are flushed before controller unregister completes.
