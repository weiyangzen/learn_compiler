# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_devlink.c

## Purpose
`i40e_devlink.c` implements the i40e driver's devlink integration. It allocates PF state as devlink private data, registers devlink info reporting and runtime parameters, exposes the generic `max_mac_per_vf` parameter, and creates a physical devlink port with switch identity derived from PCI DSN.

## Important APIs and Data Structures
- Public lifecycle APIs are `i40e_alloc_pf`, `i40e_free_pf`, `i40e_devlink_register`, `i40e_devlink_unregister`, `i40e_devlink_create_port`, and `i40e_devlink_destroy_port`.
- `i40e_dl_params` registers `DEVLINK_PARAM_GENERIC(MAX_MAC_PER_VF)` in runtime mode, backed by `i40e_max_mac_per_vf_get` and `i40e_max_mac_per_vf_set`.
- `i40e_devlink_ops` currently provides `.info_get = i40e_devlink_info_get`.
- Info helpers format serial number, management firmware version/build, firmware API version, NVM/etrack/CIVD values, and board/PBA ID.
- `enum i40e_devlink_version_type` selects fixed versus running version output for `i40e_devlink_info_put`.

## Control Flow
- `i40e_alloc_pf` calls `devlink_alloc` with private size `sizeof(struct i40e_pf)` and returns `devlink_priv`.
- `i40e_devlink_register` registers params first, logs parameter registration errors, then calls `devlink_register` regardless of parameter registration result.
- `i40e_devlink_info_get` fills a small buffer with each version/identity string, emits serial number first, then running firmware/API/bundle/UNDI values, and finally fixed board ID if present.
- `i40e_max_mac_per_vf_set` rejects changes while SR-IOV VFs are allocated, otherwise updates `pf->max_mac_per_vf`.
- `i40e_devlink_create_port` sets physical port attributes, uses `pf->hw.pf_id` as port number and devlink port index, derives switch ID from PCI DSN, and registers the port.
- Unregister/destroy functions unwind devlink registration, params, port, and allocation.

## Dependencies
- Includes `<net/devlink.h>`, `i40e.h`, and `i40e_devlink.h`.
- Uses devlink APIs for allocation, registration, params, info versions, and port registration.
- Uses PCI helpers such as `pci_get_dsn`, unaligned big-endian stores, and PF hardware fields.
- Uses i40e version helpers `i40e_info_nvm_ver`, `i40e_info_eetrack`, and `i40e_info_civd_ver`.

## Integration Points
- PF allocation in the main PCI probe path should use `i40e_alloc_pf` so `struct i40e_pf` is owned by devlink private storage.
- SR-IOV configuration interacts with `max_mac_per_vf`: the parameter cannot change after VFs exist.
- Devlink users can query firmware and board identity through `devlink info`.
- Netdevice/devlink port association depends on the created `pf->devlink_port` and physical port attributes.

## Risks
- `i40e_devlink_register` proceeds to `devlink_register` even if parameter registration fails; unregister still attempts to unregister params, so error-path behavior should be checked against devlink API expectations.
- `max_mac_per_vf` has only SR-IOV-enabled gating here; range validation, if any, must be enforced elsewhere or by devlink generic constraints.
- Switch ID depends on PCI DSN availability and uniqueness; devices without stable DSN could produce weak identity.
- Info helper buffers are 32 bytes, so added version strings must fit or use larger buffers.

## Test/Build Signals
- Build coverage checks devlink callback signatures and availability of generic version keys/parameter definitions.
- Runtime tests should verify `devlink dev info`, `max_mac_per_vf` get/set before and after SR-IOV enablement, devlink port creation/destruction, and clean unregister on probe failure or driver unload.
- Useful signals are devlink netlink errors, extack text for SR-IOV gating, and kernel logs from parameter or port registration failures.
