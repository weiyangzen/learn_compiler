# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/fwsec.c

## Purpose
`fwsec.c` prepares and boots GSP firmware-security Falcon images used for secure boot and FRTS setup. It patches firmware app interfaces with command buffers and boot parameters before loading signed Falcon firmware.

## Important APIs/Data Structures
It defines Falcon app-interface headers, DMEM mapper structures, `nvfw_fwsec_frts_cmd`, and ucode descriptor unions. Key functions are `nvkm_gsp_fwsec_patch`, descriptor-version handlers for FWSEC image setup, `nvkm_gsp_fwsec_init`, `nvkm_gsp_fwsec_boot`, `nvkm_gsp_fwsec_sb`, `nvkm_gsp_fwsec_sb_init`, and `nvkm_gsp_fwsec_frts`.

## Control Flow
Initialization parses firmware descriptors, constructs a Falcon firmware object, patches the DMEM mapper application interface with either secure-boot or FRTS commands, signs or selects the correct signature, loads the Falcon image, and boots it. FRTS command setup passes framebuffer region information from `gsp->fb.wpr2.frts`.

## Dependencies
It depends on GSP private state, BIOS PMU data, NV firmware parsers, Falcon firmware helpers, and memory addresses prepared elsewhere in GSP initialization.

## Integration Points
It supports chip `fwsec` hooks referenced by `nvkm_gsp_func` in TU102/GA100/GA102/AD102 paths and provides exported helper entry points for secure boot and FRTS flows.

## Risks
Firmware descriptor parsing and DMEM offset patching are brittle: wrong offsets corrupt firmware data. Signature selection must match fuse versions. Missing app-interface entries or unsupported descriptor versions return errors before GSP boot can continue.

## Test/Build Signals
Runtime signal is successful FWSEC image construction, load, and boot, followed by secure boot or FRTS completion without descriptor warnings.
