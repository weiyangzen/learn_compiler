# Research: sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c

## Purpose
Provides the DCN 3.1.4 register table for DMUB and the DCN314-specific PSR-SU firmware capability check. It lets the common DCN31 hardware functions operate against DCN314 register offsets and masks.

## Important APIs/Data Structures
The file exports `dmub_srv_dcn314_regs`, a `const struct dmub_srv_dcn31_regs` initialized from `DMUB_DCN31_REGS()`, `DMCUB_INTERNAL_REGS()`, and `DMUB_DCN31_FIELDS()`. It also exports `dmub_dcn314_is_psrsu_supported(struct dmub_srv *dmub)`, which returns true when `dmub->fw_version >= DMUB_FW_VERSION(8, 0, 16)`.

## Control Flow
Initialization is compile-time table construction. The only function is a direct firmware-version comparison. At runtime, `dmub_srv_hw_setup()` selects this table for `DMUB_ASIC_DCN314`, then common DCN31 functions use the selected offsets through `dmub->regs_dcn31`.

## Dependencies
Depends on `dmub_dcn314.h`, `dmub_reg.h`, `dmub_srv.h`, and generated `dcn_3_1_4_offset.h` / `dcn_3_1_4_sh_mask.h`. Local `DCN_BASE__INST0_SEG*` constants feed `BASE_INNER()` so register offsets can be computed without a runtime `dc_context`.

## Integration Points
Used by the DMUB service hardware setup for DCN314. The PSR-SU predicate is installed into `hw_funcs.is_psrsu_supported`, while the register table is used by shared DCN31 reset, mailbox, boot, GPINT, and diagnostic operations.

## Risks
The static base segment constants must match DCN314 generated headers. The PSR-SU cutoff is a firmware policy encoded in code; an incorrect threshold can enable unsupported PSR-SU or suppress a supported feature.

## Test/Build Signals
Compile-time signals include initializer shape and generated register-name compatibility. Runtime signals include correct DMUB boot on DCN314 and PSR-SU enablement only on firmware version 8.0.16 or newer.
