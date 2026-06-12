# Research: sources/linux/drivers/crypto/intel/qat/qat_common/qat_uclo.c

## Purpose
This file is the QAT microcode/object loader. It parses UOF, SUOF, and MOF firmware containers, maps images and initialization tables onto AEs, prepares authentication descriptors for signed firmware, initializes AE/local memory state, and writes AE images or MMP firmware through either raw HAL writes or authenticated FCU loading.

## Important APIs / Data Structures
- Object mapping entry points are `qat_uclo_map_obj()`, `qat_uclo_del_obj()`, and `qat_uclo_set_cfg_ae_mask()`.
- Image-write entry points are `qat_uclo_wr_all_uimage()` and `qat_uclo_wr_mimage()`.
- Internal state centers on `handle->obj_handle`, `handle->sobj_handle`, and `handle->mobj_handle`, especially `struct icp_qat_uclo_objhandle` and its AE/image/init-memory tables.
- Parsers and validators include format checks for UOF/SUOF/MOF, chunk lookup, checksum calculation, object-image compatibility checks, and MOF object extraction.
- Firmware-authentication helpers build RSA or dual-sign descriptors and load firmware via FCU control/status CSRs.

## Control Flow
`qat_uclo_map_obj()` optionally unwraps a named object from a MOF container, then dispatches to SUOF or UOF parsing based on `fw_auth`. UOF parsing maps string tables, init-memory tables, and per-image page/reg metadata, then associates images with configured AEs. Write-time flow diverges: unsigned UOF images initialize local/ustore memory, program global register symbols, fill ustore pages, and set entry PCs through HAL helpers; authenticated SUOF images are validated, copied into authentication chunks, authenticated, and then loaded AE-by-AE or by broadcast. `qat_uclo_wr_mimage()` similarly writes MMP firmware either directly into SRAM or through the authentication path.

## Dependencies
- Strongly depends on `qat_hal.c` helpers for AE mode setting, local-memory initialization, ustore writes, PC programming, and activity checks.
- Uses anti-rollback and authentication-related structures from `adf_anti_rb.h`.
- Consumes chip-specific capabilities and FCU CSR addresses from the firmware-loader handle and hardware-data setup.

## Integration Points
- This is the bridge between parsed firmware container formats and live QAT hardware state.
- It consumes firmware blobs named by device-specific hardware-data files and loaded by higher-level QAT driver code.
- It drives both AE firmware images and MMP images, so it integrates with the full accelerator bring-up sequence.

## Risks
- Parser logic is format-heavy and pointer-arithmetic-heavy; malformed firmware or offset mistakes can corrupt loader state.
- Authentication flows are sensitive to exact image sizing, chunk layout, and AE masks; mismatches cause load failures late in boot.
- AE assignment, context masks, and page mapping must agree across parsed metadata, or entry points and init data land on the wrong engines.

## Test / Build Signals
- Built as part of the QAT firmware-loader stack.
- Key validation signals are successful object parsing, no checksum/version errors, successful global init, and successful authenticated or raw image load.
- Important scenarios include UOF-only platforms, SUOF-authenticated platforms, MOF-wrapped object selection, and bad-image rejection paths.
