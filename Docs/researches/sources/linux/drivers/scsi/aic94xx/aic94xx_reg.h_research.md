# Research: sources/linux/drivers/scsi/aic94xx/aic94xx_reg.h

## Purpose
This header defines AIC94xx register address constants and inline register-context helpers. It declares the low-level register access API, exposes OCM accessors, and provides DDB/SCB site read/write/update helpers used by device, task, and hardware-interface code.

## Important APIs/data structures
Constants include revision ID `AIC9410_DEV_REV_B0`, internal base addresses such as `REG_BASE_ADDR`, `REG_BASE_ADDR_CSEQCIO`, `REG_BASE_ADDR_EXSI`, `OCM_BASE_ADDR`, `OCM_MAX_SIZE`, PCI config offsets for MBAR windows and flash BAR, and window sizes. Public register access prototypes cover byte/word/dword and string reads/writes. Macro-generated helpers include `asd_read_ocm_*`, `asd_write_ocm_*`, `asd_ddbsite_read/write_*`, `asd_scbsite_read/write_*`, `asd_ddbsite_update_word()`, `asd_ddbsite_update_byte()`, `asd_write_reg_addr()`, and `asd_get_cmdctx_size()`.

## Control flow
OCM helpers directly access MBAR1 and use barriers after reads. DDB/SCB site helpers program alternate CIO address registers and context pointers, then access `CTXACCESS`. Byte site writes perform read-modify-write around the containing word. Atomic DDB updates first verify the old value, program old/new data registers, poll `ATOMICSTATCTL` for `ATOMICDONE`, and return success, parity error, or retry-needed status.

## Dependencies
The header includes `<asm/io.h>`, `aic94xx_hwi.h`, and generated/static hardware definitions from `aic94xx_reg_def.h`. It depends on low-level accessors implemented in `aic94xx_reg.c`, adapter state from `struct asd_ha_struct`, and hardware constants such as `ALTCIOADR`, `ADDBPTR`, `ASCBPTR`, `CTXACCESS`, `AOLDDATA`, `ANEWDATA`, and atomic status bits.

## Integration points
`aic94xx_dev.c` uses DDB site helpers to program discovered devices. `aic94xx_hwi.c`, task execution, TMF, SCB, dump, SDS, and sequencer modules use register and OCM helpers for initialization and runtime operation. `asd_get_cmdctx_size()` feeds HWI context-memory sizing.

## Risks
Many helpers perform multi-register sequences without their own explicit locking beyond the underlying register accessors; callers must consider whether context pointer programming can interleave with other site accesses. Byte read-modify-write helpers are not atomic unless wrapped or using the dedicated DDB atomic update helpers. Polling in `asd_ddbsite_update_word()` has no timeout, so hardware failure could spin indefinitely. Generated register definitions must match this hardware generation exactly.

## Test/build signals
Build signals include successful inclusion by every aic94xx module and valid generated register constants. Runtime tests should validate OCM reads/writes, DDB and SCB site byte/word/dword access, atomic DDB update success/retry/error paths, DMA address register writes on 32-bit and 64-bit DMA, and command context size detection.
