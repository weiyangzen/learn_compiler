# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym53c8xx.h

## Purpose
`sym53c8xx.h` is the driver configuration header for the Symbios/LSI/NCR 53C8XX and 53C1010 SCSI driver. It converts Kconfig values into internal constants, defines default runtime setup, exposes global setup/debug variables, and centralizes limits such as tags, SG entries, targets, and LUNs.

## Important APIs/Data Structures
The main data structure is `struct sym_driver_setup`, holding max tags, burst order, LED/differential/IRQ/bus-check settings, host ID, verbosity, settle delay, NVRAM usage, and exclusion ranges. The macro `SYM_LINUX_DRIVER_SETUP` provides defaults derived from Kconfig and driver policy. Other important macros include `SYM_CONF_DMA_ADDRESSING_MODE`, `SYM_CONF_NVRAM_SUPPORT`, `SYM_CONF_GENERIC_SUPPORT`, `SYM_CONF_MAX_TAG`, `SYM_CONF_MAX_TAG_ORDER`, `SYM_CONF_MAX_SG`, `SYM_CONF_MAX_TARGET`, `SYM_CONF_MAX_LUN`, and residual/IARB policy values.

## Control Flow
This header has no runtime control flow. Compile-time conditional logic clamps configured max tags to 2..256, chooses a tag-order exponent, enables optional support blocks, and assigns default setup fields. Including C files consume these macros to size queues, select firmware support, and initialize runtime setup.

## Dependencies
The header depends on Kconfig symbols such as `CONFIG_SCSI_SYM53C8XX_DMA_ADDRESSING_MODE`, `CONFIG_SCSI_SYM53C8XX_MAX_TAGS`, and `CONFIG_SCSI_SYM53C8XX_DEFAULT_TAGS`. It also declares external globals `sym_driver_setup` and `sym_debug_flags` that must be defined by another driver object.

## Integration Points
This file is included by the Symbios driver implementation to keep driver-wide policy consistent. `sym_fw.c` indirectly relies on `SYM_CONF_GENERIC_SUPPORT`, `SYM_CONF_DMA_ADDRESSING_MODE`, and `SYM_CONF_MAX_SG` through firmware generation and relocation. Driver setup macros provide a shared interface for command-line or boot-time override code.

## Risks
Changing limits changes structure sizes, queue sizing, and firmware script layout assumptions. Tag clamping must stay synchronized with actual allocation and firmware capacity. The generic firmware support switch affects whether older chips can bind to firmware #1. DMA addressing mode affects 64-bit script patching and must match platform DMA mask logic elsewhere.

## Test/Build Signals
Build validation should compile the driver with low, default, and high tag Kconfig values to verify clamping and `SYM_CONF_MAX_TAG_ORDER`. Runtime/build signals include successful symbol resolution for `sym_driver_setup` and `sym_debug_flags`, correct default setup initialization, and driver operation under 32-bit, 40-bit, and 64-bit DMA addressing configurations where supported.
