# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_devlink.c

## Purpose

`hclge_devlink.c` implements PF devlink support for HNS3. It reports running firmware versions and supports devlink driver reinitialization reload by routing reload down/up stages through the NIC client's reset notification callbacks.

## Important APIs/Data Structures

- Public lifecycle functions: `hclge_devlink_init(struct hclge_dev *hdev)` and `hclge_devlink_uninit(struct hclge_dev *hdev)`.
- `hclge_devlink_ops` provides `.info_get`, `.reload_actions`, `.reload_down`, and `.reload_up`.
- `hclge_devlink_info_get()` reports `DEVLINK_INFO_VERSION_GENERIC_FW` from `hdev->fw_version`.
- `hclge_devlink_scc_info_get()` queries SCC firmware version through `hclge_query_scc_version()` and publishes it as `"fw.scc"` for devices newer than V2.
- `hclge_devlink_reload_down()` and `hclge_devlink_reload_up()` perform driver reinit reload stages.
- `struct hclge_devlink_priv` stores the back pointer from devlink private data to `struct hclge_dev`.

## Control Flow

Initialization allocates a devlink instance with `devlink_alloc()`, stores `hdev` in the devlink private area, records the devlink pointer in `hdev->devlink`, and registers it. Uninitialization unregisters and frees the stored devlink.

`info_get` formats firmware version bytes from `hdev->fw_version`, publishes the generic running firmware version, then conditionally queries and publishes SCC version for newer devices.

`reload_down` rejects reload while reset handling is active. For `DEVLINK_RELOAD_ACTION_DRIVER_REINIT`, it takes RTNL, calls the NIC client's `reset_notify()` with `HNAE3_DOWN_CLIENT`, then `HNAE3_UNINIT_CLIENT`, and releases RTNL. `reload_up` sets the performed action bit, takes RTNL, calls `HNAE3_INIT_CLIENT`, then `HNAE3_UP_CLIENT`, and releases RTNL. Unsupported actions return `-EOPNOTSUPP`.

## Dependencies

The file includes `<net/devlink.h>` and `hclge_devlink.h`. It depends on firmware version masks/shifts from HNAE3, `hclge_query_scc_version()`, the PF `hclge_dev` layout, PCI device state, `hdev->nic_client->ops->reset_notify`, RTNL locking, and HNAE3 client notification enums.

## Integration Points

The devlink object is stored in `hdev->devlink` and tied to the PCI device passed to `devlink_alloc()`. Devlink userspace `info` requests reach firmware version reporting, and devlink `reload action driver_reinit` reaches the same client down/uninit/init/up path used by reset-style reconfiguration. The implementation avoids direct hardware reset and instead delegates client lifecycle to existing NIC client operations.

## Risks

Reload relies on `hdev->nic_client` and its callbacks being valid. It checks `HCLGE_STATE_RST_HANDLING` but does not otherwise serialize with every possible PF state transition beyond RTNL during client notifications. If `HNAE3_DOWN_CLIENT` succeeds and `HNAE3_UNINIT_CLIENT` fails, devlink receives the error after partial down progression. Firmware version formatting assumes byte masks and shifts match the stored integer layout.

## Test/Build Signals

Build signals include compatibility with the kernel devlink operations signature and reload action fields. Runtime signals include `devlink dev info` showing the generic firmware version and, on supported revisions, `fw.scc`; `devlink reload action driver_reinit` calling down/uninit and init/up successfully; unsupported reload actions returning `-EOPNOTSUPP`; and reload during reset returning `-EBUSY`.
