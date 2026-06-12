# Research: sources/linux/drivers/staging/rtl8723bs/include/sdio_ops_linux.h

## Purpose
Declares Linux SDIO command and data-transfer primitives used by the Realtek SDIO interface layer.

## Important APIs/Data Structures
Defines sentinel error values `SDIO_ERR_VAL8`, `SDIO_ERR_VAL16`, and `SDIO_ERR_VAL32`. Functions include raw and wrapped CMD52 read/write, `sd_read8`, `sd_read32`, `_sd_read`, `sd_read`, `sd_write8`, `sd_write32`, `_sd_write`, `sd_write`, and `rtw_sdio_set_irq_thd`.

## Control Flow
Low-level SDIO operations perform CMD52 byte access and block/buffer reads/writes through `struct intf_hdl`. Higher wrappers likely add error handling around raw operations. IRQ thread registration binds an SDIO interrupt thread handle to `dvobj_priv`.

## Dependencies
Depends on `struct intf_hdl`, `struct dvobj_priv`, and Linux SDIO implementation details.

## Integration Points
Used by `sdio_ops.h` to populate `rtw_io.h` operation tables and by HAL/SDIO interrupt code.

## Risks
Error sentinels can be mistaken for real register values if callers ignore `err`. SDIO read/write context rules and IRQ-thread lifetime must be respected.

## Test/Build Signals
Runtime signals include reliable CMD52 access, 32-bit register reads/writes, bulk SDIO reads/writes, and interrupt thread setup/teardown without stale handles.
