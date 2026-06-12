# Research: sources/linux/drivers/media/platform/ti/am437x/am437x-vpfe.h

## Purpose
This header defines the AM437x VPFE driver's internal data structures, CCDC configuration models, hardware-interface enums, buffer wrappers, format descriptors, and main device state.

## Important APIs/Data Structures
`enum vpfe_hw_if_type` describes raw Bayer, BT.656, BT.656 10-bit, and external-sync YCbCr bus modes. `struct vpfe_hw_if_param` carries interface type, sync polarities, and bus width from firmware/platform configuration.

`struct vpfe_subdev_info` and `struct vpfe_config` describe the connected subdevice, input, route data, async connection pointers, and CCDC bus parameters. `struct vpfe_cap_buffer` wraps a vb2 buffer for DMA queueing.

CCDC state is split between raw (`struct ccdc_params_raw`) and YCbCr (`struct ccdc_params_ycbcr`) parameter structures inside `struct ccdc_config`. `struct vpfe_ccdc` stores CCDC config plus a register context array for suspend/resume. `struct vpfe_fmt` maps fourcc, media bus code, and bus bits per pixel. `struct vpfe_device` is the full runtime object used by the C file.

## Control Flow
The header has only inline helpers and declarations. `ccdc_gamma_width_max_bit()` and `ccdc_data_size_max_bit()` support validation of raw CCDC A-law/data-size configuration. All other control flow is in `am437x-vpfe.c`.

## Dependencies
It includes Linux clock, completion, device, I/O, I2C, and V4L2 headers; media V4L2/vb2 headers; platform UAPI data from `linux/am437x-vpfe.h`; and local register offsets from `am437x-vpfe_regs.h`.

## Integration Points
This header is the contract between VPFE implementation code and AM437x register definitions/UAPI. It models firmware-provided parallel bus properties and subdevice routing, and it stores state needed by V4L2, vb2, IRQ, and PM paths.

## Risks
`VPFE_MAX_SUBDEV` and `VPFE_MAX_INPUTS` are both fixed at one, so parser or platform changes that expose more endpoints would exceed the intended model. The context array size is tied to `VPFE_REG_END`; register offset changes must keep the array large enough. The raw/YCbCr union-like CCDC config requires callers to respect `if_type` before reading fields.

## Test/Build Signals
Compilation of `am437x-vpfe.c` validates struct and enum use. Runtime coverage should exercise both raw and YCbCr paths, since many fields are mode-specific and only one branch is active at a time.
