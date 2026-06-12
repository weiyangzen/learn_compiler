# Research: sources/linux/drivers/soc/samsung/s3c-pm-check.c

## Purpose
This file implements legacy Samsung S3C suspend/resume memory integrity checking. It calculates CRC32 values over system RAM before suspend, compares them after resume, and reports memory corruption regions.

## Important APIs/data structures
Global state consists of `crc_size` and the allocated `crcs` array. `run_fn_t` is a callback type used while walking the `iomem_resource` tree. Public functions are `s3c_pm_check_prepare()`, `s3c_pm_check_store()`, `s3c_pm_check_restore()`, and `s3c_pm_check_cleanup()`.

## Control flow
`s3c_pm_check_prepare()` walks system RAM resources, counts chunks of `CONFIG_SAMSUNG_PM_CHECK_CHUNKSIZE` KiB, and allocates CRC storage. `s3c_pm_check_store()` computes CRCs over each RAM chunk before sleep. `s3c_pm_check_restore()` recomputes CRCs after resume, skipping chunks that overlap the current stack page or CRC storage. `s3c_pm_check_cleanup()` frees the allocation later, outside the constrained resume path.

## Dependencies
The implementation depends on Linux resource tree traversal, `IORESOURCE_SYSTEM_RAM`, `phys_to_virt()`, `crc32_le()`, `kmalloc()`/`kfree()`, and Samsung PM debug macros from `s3c-pm.h`.

## Integration points
The S3C PM suspend code calls the exported lifecycle functions at specific suspend/resume phases. The chunk size is controlled by `CONFIG_SAMSUNG_PM_CHECK_CHUNKSIZE`.

## Risks
The code assumes lowmem-style `phys_to_virt()` mappings for all checked RAM. Pointer arithmetic on `void *` is compiler-extension dependent but conventional in kernel code. The stack-page calculation casts an address through `u32`, so this code is intended for 32-bit Samsung platforms. CRC storage allocation failure disables checking.

## Test/build signals
Build should fail early if `CONFIG_SAMSUNG_PM_CHECK_CHUNKSIZE < 1`. Runtime validation includes debug logs showing RAM areas and block counts, no false CRC errors across normal suspend/resume, and intentional corruption tests producing `Restore CRC error` messages.
