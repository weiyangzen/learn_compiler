# Research: sources/linux/drivers/mtd/devices/mtdram.c

## Purpose
This module creates a single vmalloc-backed RAM MTD device for testing MTD users. It simulates erase, read, write, and point operations over volatile memory initialized to erased `0xff`.

## Important APIs/Data Structures
- Module parameters: `total_size`, `erase_size`, and `writebuf_size`.
- Global `mtd_info` pointer because the driver supports only one device.
- `mtdram_init_device()` initializes an externally provided `mtd_info` and backing address.
- MTD callbacks: `ram_erase()`, `ram_point()`, `ram_unpoint()`, `ram_read()`, and `ram_write()`.
- `check_offs_len()` validates erase address and length alignment to erase blocks.

## Control Flow
On init, the module validates `total_size`, allocates an `mtd_info`, allocates `MTDRAM_TOTAL_SIZE` bytes with `vmalloc()`, registers the MTD via `mtdram_init_device()`, and fills the region with `0xff`. Erase validates block alignment and memsets the requested range to `0xff`. Read and write are direct copies. Exit unregisters the MTD and frees the backing memory and `mtd_info`.

## Dependencies
- MTD core and `linux/mtd/mtdram.h`.
- `vmalloc()`, `vfree()`, page helpers, and `vmalloc_to_pfn()` for optional physical address reporting in `_point`.
- Kconfig defaults `CONFIG_MTDRAM_TOTAL_SIZE` and `CONFIG_MTDRAM_ERASE_SIZE`.

## Integration Points
- Registers as `"mtdram test device"`.
- Exports `mtdram_init_device()` for other code that wants to register a provided RAM area with the same callback set.
- MTD point users can obtain a virtual pointer and, when possible, a contiguous physical range.

## Risks
- Volatile test storage loses content on unload or reboot.
- Read/write/point rely on MTD core bounds validation.
- Physical contiguity for vmalloc-backed memory is partial; `_point` must trim `retlen` when pages are non-contiguous.
- Very large `total_size` can exhaust vmalloc space.

## Test/Build Signals
- Successful init produces a registered RAM MTD with size and erase geometry from parameters.
- Invalid zero size returns `-EINVAL`; allocation or registration failures unwind memory.
- Erase alignment errors are observable through `-EINVAL` and debug logs.
