# Research: sources/linux/drivers/net/ethernet/broadcom/bnge/bnge_devlink.c

## Purpose
This file implements devlink allocation, registration, teardown, and `info_get` reporting for the BNGE driver. It exposes serial, board, ASIC, running firmware, management API, and stored firmware information through the devlink interface.

## Important APIs/Data Structures
- `bnge_devlink_alloc()` allocates a devlink instance and returns its private `struct bnge_dev`.
- `bnge_devlink_register()` and `bnge_devlink_unregister()` expose or remove the devlink object.
- `bnge_devlink_free()` releases the devlink allocation.
- `bnge_devlink_info_get()` populates devlink info fields.
- `bnge_vpd_read_info()` reads board part number and serial number from PCI VPD.
- `bnge_dl_info_put()` selects fixed, running, or stored devlink version reporting.

## Control Flow
PCI probe calls `bnge_devlink_alloc()` early. Allocation creates a devlink with BNGE ops, stores the BNGE device in PCI driver data, reads the PCI DSN, and reads VPD board identity. After firmware registration, `bnge_devlink_register()` publishes the object. When users request devlink info, the callback emits serial/board fields, ASIC ID/revision, running firmware package and versions from `bd->ver_resp`, management API support from `bd->hwrm_ver_supp`, and stored firmware data from an HWRM NVM query when valid. Remove unregisters and frees devlink state.

## Dependencies
- Depends on Linux devlink, PCI, unaligned helpers, and netlink extack reporting.
- Depends on BNGE HWRM library for NVM device info.
- Uses firmware version fields stored in `struct bnge_dev` by HWRM version discovery in the core path.

## Integration Points
- `bnge_core.c` owns the timing of allocation, registration, unregistration, and free.
- Devlink-private storage is the canonical allocation source for `struct bnge_dev`.
- PCI VPD and DSN values are surfaced as devlink board/serial identity.
- HWRM version and NVM data connect firmware management state to user-visible devlink info.

## Risks
- `bnge_dl_info_put()` intentionally suppresses NCSI and RoCE version keys, so those values are computed but not reported through that helper.
- `bnge_devlink_info_get()` calls `bnge_hwrm_nvm_dev_info()` but does not check its return before inspecting flags, so failed queries could leave output data undefined unless the helper guarantees clearing.
- String buffers are fixed size and rely on bounded copies/formatting; firmware-provided strings must remain terminated or bounded.
- Devlink must be unregistered before freeing firmware/HWRM state used by info callbacks.

## Test/Build Signals
- Build coverage requires devlink and PCI support.
- Runtime validation includes successful `devlink dev info` output after probe, correct board serial/part extraction from VPD, correct firmware version fields, and no info callback errors during remove/unregister races.
