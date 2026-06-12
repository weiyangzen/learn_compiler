# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3vf/hclgevf_devlink.c

## Purpose

`hclgevf_devlink.c` integrates the HNS3 VF driver with Linux devlink. It reports running firmware version information and supports devlink driver reinitialization reload by calling the VF NIC client's reset notification hooks in down/uninit and init/up phases.

## Important APIs and Data Structures

- `hclgevf_devlink_info_get()` formats `hdev->fw_version` into a dotted four-byte firmware version string and publishes it as `DEVLINK_INFO_VERSION_GENERIC_FW`.
- `hclgevf_devlink_reload_down()` handles `DEVLINK_RELOAD_ACTION_DRIVER_REINIT` by calling NIC client reset notifications for `HNAE3_DOWN_CLIENT` and `HNAE3_UNINIT_CLIENT`.
- `hclgevf_devlink_reload_up()` handles the matching reload-up phase with `HNAE3_INIT_CLIENT` and `HNAE3_UP_CLIENT`, and records the performed action bit.
- `hclgevf_devlink_ops` wires `info_get`, supported reload action bits, `reload_down`, and `reload_up`.
- `hclgevf_devlink_init()` allocates a devlink instance with `struct hclgevf_devlink_priv`, stores the VF device pointer, saves `hdev->devlink`, and registers devlink.
- `hclgevf_devlink_uninit()` unregisters and frees the devlink instance.

## Control Flow

Devlink initialization happens after the VF device has a PCI device and `struct hclgevf_dev`. `devlink_alloc()` reserves private storage, `devlink_priv()` stores `hdev`, and `devlink_register()` exposes the instance. Uninit reverses registration and frees it.

For info requests, devlink calls `hclgevf_devlink_info_get()`, which extracts four version bytes from `hdev->fw_version` using HNAE3 masks/shifts, formats them into a fixed local buffer, and passes the string to devlink core.

For reload, devlink first calls reload-down. The function refuses to proceed if `HCLGEVF_STATE_RST_HANDLING` is set. For driver reinit it takes RTNL, asks the NIC client to go down, then uninitializes it, releasing RTNL on each return path. Reload-up similarly takes RTNL and performs init then up notifications. Unsupported reload actions return `-EOPNOTSUPP`.

## Dependencies

- Linux devlink API from `<net/devlink.h>`.
- `hclgevf_devlink.h`, which includes VF main definitions.
- VF state bit `HCLGEVF_STATE_RST_HANDLING`, `struct hclgevf_dev`, `struct hnae3_handle`, NIC client reset notification ops, and HNAE3 firmware version masks/shifts.
- RTNL lock for client down/up/uninit/init notification sequencing.

## Integration Points

- VF probe calls `hclgevf_devlink_init()` and remove/unwind calls `hclgevf_devlink_uninit()`.
- Userspace `devlink dev info` reads firmware version through `info_get`.
- Userspace `devlink dev reload action driver_reinit` drives the VF NIC client lifecycle through reset notification hooks.
- The reload path coordinates with existing reset handling by checking `HCLGEVF_STATE_RST_HANDLING`.

## Risks

- Reload assumes `hdev->nic_client` and its `ops->reset_notify` are valid. Init ordering must guarantee this before devlink registration.
- `hclgevf_devlink_uninit()` does not check for a null `hdev->devlink`; callers must only call it after successful init or guard externally.
- Reload-down can leave the client down/uninitialized if reload-up is not called or fails; devlink core sequencing should manage this, but error recovery depends on caller behavior.
- Firmware version formatting uses `%lu` with field extraction results; type expectations should remain compatible with `hnae3_get_field()` return type.
- Concurrent driver reset is rejected, but other concurrent lifecycle events must still be serialized by driver core/RTNL/devlink ordering.

## Test and Build Signals

- Build should compile against the kernel devlink ops signatures used here.
- Runtime `devlink dev info` should show a `fw` running version matching `hdev->fw_version` byte fields.
- Runtime reload test should invoke down/uninit then init/up client notifications and reject reload while VF reset handling is active.
- Error-path tests should cover failed `devlink_alloc()`, failed client reset notification in each phase, and unsupported reload actions.
