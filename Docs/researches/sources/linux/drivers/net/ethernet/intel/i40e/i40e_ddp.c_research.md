# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_ddp.c

## Purpose
`i40e_ddp.c` implements Dynamic Device Personalization profile loading and rollback for i40e through the ethtool flash interface. It validates DDP package headers, checks loaded profile identity and overlap constraints, writes or rolls back profile data through firmware/AdminQ helpers, updates firmware profile tracking information, and stores loaded profile blobs in memory for later restore.

## Important APIs and Data Structures
- The external entry point is `i40e_ddp_flash(struct net_device *netdev, struct ethtool_flash *flash)`.
- Internal validation and loading helpers include `i40e_ddp_is_pkg_hdr_valid`, `i40e_ddp_load`, `i40e_ddp_restore`, `i40e_ddp_does_profile_exist`, `i40e_ddp_does_profile_overlap`, `i40e_add_pinfo`, and `i40e_del_pinfo`.
- `struct i40e_ddp_profile_list` mirrors the firmware profile list returned by `i40e_aq_get_ddp_list`.
- `struct i40e_ddp_old_profile_list` stores a list node, original blob size, and copied DDP package bytes for rollback.
- It manipulates package/profile metadata structures such as `struct i40e_package_header`, `struct i40e_metadata_segment`, `struct i40e_profile_segment`, `struct i40e_profile_section_header`, and `struct i40e_profile_info`.

## Control Flow
- `i40e_ddp_flash` first requires flash region `100` and physical function `0`.
- If `flash->data` is not `"-"`, it builds a firmware path under `intel/i40e/ddp/`, calls `request_firmware`, validates and loads the package with `i40e_ddp_load`, and stores a copy of the loaded blob on `pf->ddp_old_prof` if allocation succeeds.
- If `flash->data` is `"-"`, it calls `i40e_ddp_restore` to remove the first saved profile from the in-memory rollback list, or returns `-ENOENT` when none exists.
- `i40e_ddp_load` validates the package header, locates metadata and i40e profile segments, builds comparable profile info, checks duplicate/overlap conditions, writes or rolls back the profile, and then adds or removes profile tracking info in firmware.
- Header validation rejects unsupported major versions, sizes above 4G, undersized packages, excessive segment tables, misaligned segment offsets, and segment offsets outside the package.
- Profile overlap rules reject group `0x00` and reject mismatched non-`0xFF` group IDs against loaded profiles.

## Dependencies
- Includes `<linux/firmware.h>` and `i40e.h`.
- Uses firmware loader APIs `request_firmware` and `release_firmware`.
- Uses i40e firmware/profile helpers such as `i40e_aq_get_ddp_list`, `i40e_aq_write_ddp`, `i40e_find_segment_in_package`, `i40e_write_profile`, and `i40e_rollback_profile`.
- Relies on kernel list management, `kzalloc`, `kfree`, `netdev_err`, `netdev_warn`, and `netdev_info`.

## Integration Points
- Registered from the driver's ethtool operations as the flash callback, with DDP operations multiplexed by `flash->region`.
- Uses `netdev_priv` to navigate from `net_device` to VSI and PF state, including `pf->hw` and `pf->ddp_old_prof`.
- Firmware files are expected below the standard firmware search path at `intel/i40e/ddp/<name>`.
- Loaded profile state is tracked both in NIC firmware and in the driver's rollback list.

## Risks
- Rollback is only possible if allocating and copying the loaded firmware blob succeeds; the new profile can remain loaded without an in-memory rollback copy.
- The rollback list stores profiles in memory and restores only the first list entry, so multiple loads rely on list ordering and lifetime of `pf->ddp_old_prof`.
- `i40e_ddp_is_pkg_hdr_valid` validates package-level segment offsets but `i40e_ddp_load` still depends on package helper correctness for segment structure contents.
- Duplicate and overlap detection depend on firmware returning a trustworthy profile list with a sane `p_count`.
- DDP operations are restricted to PF function 0, so multi-function setups must route profile operations through the expected interface.

## Test/Build Signals
- Build coverage needs ethtool flash support, firmware loader APIs, and DDP structure definitions from i40e headers.
- Runtime tests should cover invalid region, non-PF0 rejection, missing firmware file, malformed package header, duplicate profile, overlapping profile, unsupported device profile, successful load, and restore via `"-"`.
- Useful signals are ethtool return codes, netdev log messages, firmware profile list contents, and success/failure returns from `i40e_write_profile`, `i40e_rollback_profile`, and tracking-info writes.
