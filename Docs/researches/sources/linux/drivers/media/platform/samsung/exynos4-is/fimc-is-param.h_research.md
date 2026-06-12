# Research: sources/linux/drivers/media/platform/samsung/exynos4-is/fimc-is-param.h

## Purpose
This header defines the FIMC-IS shared parameter-region ABI used between the host driver and firmware. It contains parameter bit numbers, command values, format/order enums, packed parameter block structures, EXIF/face/debug shared-region structures, and setter/update prototypes.

## Important APIs/data structures
Key definitions include `FIMC_IS_CONFIG_TIMEOUT`, default scenario sizes/rates, `FIMC_IS_MAGIC_NUMBER`, `FIMC_IS_PARAM_MAX_SIZE`, `enum is_param_bit`, interrupt IDs, OTF/DMA/control command constants, ISP AA/AWB/flash/effect/ISO/adjust/metering/AFC constants, FD config constants, and packed structs such as `param_control`, `param_otf_input`, `param_dma_input`, `param_otf_output`, `param_dma_output`, `isp_param`, `drc_param`, `fd_param`, `is_param_region`, `is_region`, and `is_share_region`.

## Control flow
The header has no runtime flow. Its enum order controls the pending-parameter bitmap traversed in `fimc-is-param.c`, and its packed structures define what gets copied into shared memory for firmware consumption.

## Dependencies
It includes compiler attributes for packing and assumes integer types are available through including files. Runtime users include `fimc-is.h`, `fimc-is-param.c`, `fimc-is-regs.c`, and ISP control/video code.

## Integration points
`struct fimc_is` points `is_p_region` at an `is_region` inside coherent memory. `fimc-is-param.c` fills these structs, while `fimc-is-regs.c` sends pending bitmap metadata to firmware with `HIC_SET_PARAMETER`. Firmware checks the magic/shared region and writes status/debug data back into the same layout.

## Risks
This is firmware ABI: packing, field order, enum values, and fixed 64-byte parameter block sizes must not drift. There is a suspicious extra `};` after `struct param_scaler_input_crop`, which build coverage would catch if present in the compiled tree. Some prototype names are not defined in the listed `.c` file, indicating stale or external expectations.

## Test/build signals
Build signals are strict: syntax, packed struct definitions, and prototypes must compile for all FIMC-IS objects. Runtime signals include firmware magic-number validation, successful parameter set commands, correct DMA2 output address offset use, and sane debug/share-region contents.
