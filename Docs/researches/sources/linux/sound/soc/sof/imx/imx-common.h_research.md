# Research: sources/linux/sound/soc/sof/imx/imx-common.h

## Purpose
Defines shared i.MX SOF macros, chip descriptors, common runtime data, chip operation hooks, DAI descriptor helpers, and exported common ops.

## Important APIs/Data Structures
Key macros include `get_chip_info()`, `get_chip_pdata()`, `IMX_SOF_DEV_DESC()`, and DAI entry builders. Main structures are `struct imx_ipc_info`, `struct imx_chip_ops`, `struct imx_memory_info`, `struct imx_chip_info`, and `struct imx_common_data`.

## Control Flow
Inline wrappers call optional chip hooks for core kick, shutdown, reset, and probe, defaulting to success when a hook is absent.

## Dependencies
Includes clocks, OF platform support, SOF OF device declarations, SOF ops, and Xtensa headers.

## Integration Points
Used by `imx-common.c`, `imx8.c`, and `imx9.c` to share descriptor creation and operation dispatch.

## Risks
The descriptor macro assumes IPC3 and default `imx/sof` paths; platforms needing IPC4 or different defaults must not use it unchanged.

## Test/Build Signals
Compile-time use validates macro-generated descriptors and inline hook calls. Runtime checks come from correct chip info dispatch.
