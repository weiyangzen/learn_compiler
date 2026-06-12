# Research: sources/linux/drivers/staging/rtl8723bs/include/drv_types_sdio.h

## Purpose
This header defines the SDIO-specific per-device data embedded in `struct dvobj_priv`. It captures the Linux SDIO function pointer, transfer mode flags, block length, and IRQ thread handle needed by the RTL8723BS SDIO bus layer.

## Important APIs and Data Structures
The central structure is `struct sdio_data`, with `func_number`, `tx_block_mode`, `rx_block_mode`, `block_transfer_len`, `struct sdio_func *func`, and `void *sys_sdio_irq_thd`. It includes Linux SDIO headers `<linux/mmc/sdio_func.h>` and `<linux/mmc/sdio_ids.h>`.

## Control Flow
There is no executable control flow. Runtime SDIO code fills this structure during interface setup outside this file, then the listed SDIO operations consult it for block transfer length and the Linux device pointer.

## Dependencies
The header depends on Linux MMC/SDIO definitions. It is included by `drv_types.h`, which embeds `struct sdio_data intf_data` inside `struct dvobj_priv`.

## Integration Points
`drv_types.h` exposes `dvobj->intf_data` to all listed files. `sdio_ops.c` uses `block_transfer_len` to round port read/write sizes and accesses the function device indirectly. `drv_types.h` uses `intf_data.func->dev` in `dvobj_to_dev()`, which `rtl8723b_hal_init.c` uses for `request_firmware()`.

## Risks
`func` must be initialized before firmware loading or any call to `dvobj_to_dev()`. `block_transfer_len` must match host/card configuration or SDIO port IO may be mis-sized. The opaque `sys_sdio_irq_thd` has no type safety in this header.

## Test and Build Signals
Build signals include Linux MMC headers available and `struct dvobj_priv` embedding this type. Runtime signals include a non-NULL `func`, valid block size for RX/TX FIFO transfers, and successful SDIO interrupt handling through the stored IRQ-thread context.
