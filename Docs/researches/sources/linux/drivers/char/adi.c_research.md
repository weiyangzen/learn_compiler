# Research: sources/linux/drivers/char/adi.c

## Purpose
This file implements a privileged SPARC64 ADI misc character device. It exposes reads and writes of memory color/data tags via the MCD ASI and is intended for privileged software that needs direct access to ADI metadata.

## Important APIs/data structures
- `read_mcd_tag()` and `set_mcd_tag()`: inline assembly helpers that perform `ldxa`/`stxa` against `ASI_MCD_REAL` with exception-table fixups.
- `adi_read()` / `adi_write()`: userspace-facing bulk tag read/write paths.
- `adi_llseek()`: custom seek semantics with unsigned offsets.
- `adi_fops`: misc-device file operations.
- `adi_miscdev`: dynamic-minor misc device descriptor.

## Control flow
- Module init checks `adi_capable()` and registers a misc device named after `KBUILD_MODNAME`.
- Reads compute an ADI memory offset as `f_pos * adi_blksize()`, repeatedly fetch one tag byte per ADI block, stage data into a temporary buffer, and copy it to userspace in chunks.
- Writes copy userspace bytes into a staging buffer, then emit one tag store per ADI block and end with a memory barrier.
- `llseek` supports `SEEK_SET` and `SEEK_CUR`, rejects `SEEK_END`, `SEEK_DATA`, and `SEEK_HOLE`, and sets `FOP_UNSIGNED_OFFSET`.

## Dependencies
- SPARC64-specific ADI helpers such as `adi_blksize()` and `adi_capable()`.
- ASI access via `<asm/asi.h>`.
- Misc-device framework and userspace copy helpers.

## Integration points
- Exposes a misc char device to privileged userspace for direct tag inspection and modification.
- Depends on platform ADI capability being enabled before registration.

## Risks
- The interface is intentionally privileged and low-level; incorrect writes can corrupt memory-tag metadata.
- `adi_read()` loops while `bytes_read < count` but sizes its staging buffer to `min(count, PAGE_SIZE)`, so correctness relies on the chunking logic staying aligned with the caller’s requested count.
- Fault handling is assembly-level and SPARC-specific, which makes maintenance and portability difficult.

## Test/build signals
- Built only for `CONFIG_ADI` on `SPARC64`.
- Runtime signals include successful misc registration and correct `-EPERM` rejection when ADI is not supported.
- There are no in-file tests; practical validation is userspace read/write against the misc node on ADI-capable hardware.
