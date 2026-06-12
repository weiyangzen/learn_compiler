# Research: sources/linux/drivers/s390/cio/scm.c

## Purpose
`scm.c` recognizes and maintains s390 storage class memory devices. It registers an `scm` bus, discovers SCM address-list entries through CHSC, creates/updates `scm_device` objects, exposes attributes, and dispatches EADM AOB completions to SCM drivers.

## Important APIs and Data Structures
- Exports `scm_driver_register()`, `scm_driver_unregister()`, and `scm_irq_handler()`.
- Uses `struct scm_device`, `struct scm_driver`, `struct sale`, `struct chsc_scm_info`, and AOB request headers.
- Defines sysfs read-only attributes: `persistence`, `oper_state`, `data_state`, `rank`, `release`, and `res_id`.
- Maintains `scm_root` as the parent root device for SCM devices.

## Control Flow
- `scm_init()` registers the bus, registers the root device, and calls `scm_update_information()`.
- `scm_update_information()` loops over CHSC SCM info pages using continuation tokens, then calls `scm_add()` for each batch.
- `scm_add()` finds an existing device by address to update state or allocates/registers a new device.
- `scmdev_update()` updates rank/operational state, notifies the bound driver on change, and emits a userspace `KOBJ_CHANGE`.
- `scm_irq_handler()` extracts the request header from an AOB and calls the bound driver completion handler.

## Dependencies
- Depends on CHSC SCM information calls, EADM AOB layout from `<asm/eadm.h>`, Linux device/bus/sysfs core, and exported symbol support.

## Integration Points
- EADM subchannel interrupt handling calls `scm_irq_handler()`.
- SCM class drivers bind through `scm_driver_register()` and receive probe/remove/notify/handler callbacks.
- Userspace observes devices under the `scm` bus with modalias `scm:scmdev` and sysfs attributes.

## Risks
- Device discovery relies on CHSC response length arithmetic; malformed or unexpected lengths could affect entry count.
- `scm_irq_handler()` assumes a valid bound driver and handler for the SCM device.
- This snapshot contains an apparent extra `{` in `check_address()`, a build-risk signal.
- `scm_add()` uses `kzalloc_obj(*scmdev)` without an explicit GFP argument in this snapshot, which should be checked against local macro definitions.

## Test/Build Signals
- Build should include CHSC SCM structures and bus/device APIs.
- Runtime tests should cover initial discovery, continuation tokens, updating existing devices, driver notification, sysfs attribute reads under device lock, AOB completion dispatch, and availability notification through `scm_process_availability_information()`.
