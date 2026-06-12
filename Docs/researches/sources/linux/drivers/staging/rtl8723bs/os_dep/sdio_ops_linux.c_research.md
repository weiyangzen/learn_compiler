# Research: sources/linux/drivers/staging/rtl8723bs/os_dep/sdio_ops_linux.c

## Purpose
`sdio_ops_linux.c` implements Linux SDIO register and memory I/O primitives for rtl8723bs. It wraps CMD52 byte accesses, CMD53 block/buffer accesses, 8-bit and 32-bit helpers, host-claim coordination, surprise-removal checks, and retry/error escalation for selected 32-bit operations.

## Important APIs/Data Structures
- `rtw_sdio_claim_host_needed()` determines whether the current context must call `sdio_claim_host()`, skipping the claim inside the recorded SDIO IRQ thread.
- `rtw_sdio_set_irq_thd()` stores the active IRQ thread handle in `struct sdio_data`.
- `_sd_cmd52_read()` and `_sd_cmd52_write()` perform unclaimed byte-by-byte CMD52 access.
- `sd_cmd52_read()` and `sd_cmd52_write()` add host claim/release around the CMD52 helpers.
- `sd_read8()` and `sd_write8()` perform single-byte I/O.
- `sd_read32()` and `sd_write32()` perform 32-bit I/O with retry loops and continual I/O error tracking.
- `_sd_read()`/`sd_read()` and `_sd_write()`/`sd_write()` perform CMD53 memory transfers, with byte fallback for one- and two-byte counts.

## Control Flow
Each public wrapper derives the adapter and `dvobj_priv` from `struct intf_hdl`, then obtains `struct sdio_func` from `dvobj->intf_data`. If `bSurpriseRemoved` is set, reads return zero or `-EPERM` and writes no-op or return `-EPERM`. Otherwise wrappers claim the host unless already running in the SDIO IRQ thread, call the unclaimed helper or Linux SDIO primitive, then release the host.

For 32-bit reads and writes, an initial SDIO error triggers up to `SD_IO_TRY_CNT` retries. Shutdown or missing-device errors set `bSurpriseRemoved`; repeated errors increment the device object's continual I/O error counter and can also mark surprise removal. A successful retry resets the continual error counter.

## Dependencies
The file depends on Linux SDIO APIs (`sdio_readb`, `sdio_writeb`, `sdio_readl`, `sdio_writel`, `sdio_memcpy_fromio`, `sdio_memcpy_toio`, host claim/release), Linux error codes, and rtl8723bs structures/functions from `drv_types.h`, including `struct intf_hdl`, `struct dvobj_priv`, `struct sdio_data`, `rtw_inc_and_chk_continual_io_error()`, and `rtw_reset_continual_io_error()`.

## Integration Points
The SDIO operation table installed by `sdio_set_intf_ops()` points generic driver I/O wrappers at these functions. `sdio_intf.c` records the IRQ thread so these routines can safely run under interrupt handling without re-claiming the host. Core register access through `rtw_read*()`/`rtw_write*()` eventually reaches these helpers.

## Risks
- Only 32-bit helpers update continual I/O error tracking; CMD52 and bulk CMD53 failures return errors without that escalation.
- Returning success-like zero values when `bSurpriseRemoved` is already set can hide failures from callers that do not separately check removal state.
- Callers of unclaimed `_sd_*` functions must already hold the SDIO host or run in the IRQ context.
- One- and two-byte CMD53 requests are converted into byte loops, which can differ from block-transfer behavior.

## Test/Build Signals
- Build coverage should catch SDIO API signature changes and `struct sdio_data` field drift.
- Fault-injection tests should exercise retry, `-ESHUTDOWN`, `-ENODEV`, and continual-error threshold behavior.
- IRQ-context tests should verify no nested host claim occurs while `sys_sdio_irq_thd` matches `current`.
- Data-path tests should compare byte, 32-bit, and bulk transfers for alignment and count edge cases.
