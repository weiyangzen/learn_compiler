# Research: sources/linux/drivers/firmware/broadcom/bcm47xx_nvram.c

## Purpose
This file provides early and runtime access to Broadcom BCM47xx-style flash NVRAM. It locates, copies, and parses a fixed-size NVRAM blob containing `name=value` strings, then exports helpers for retrieving variables, GPIO mappings, and the raw contents after the NVRAM header.

## Important APIs/Data Structures
- `bcm47xx_nvram_init_from_iomem()` initializes from an already mapped NVRAM region.
- `bcm47xx_nvram_init_from_mem()` maps a physical flash range and searches common NVRAM offsets.
- `bcm47xx_nvram_getenv()` returns the string value for a named NVRAM variable.
- `bcm47xx_nvram_gpio_pin()` searches `gpio0` through `gpio31` for a named function.
- `bcm47xx_nvram_get_contents()` returns a vmalloc copy of all NVRAM data after `struct nvram_header`.
- `struct nvram_header` models the Broadcom header, including magic, length, CRC/version/init fields, and memory configuration words.
- `nvram_buf` and `nvram_len` are global storage for the copied NVRAM.

## Control Flow
Initialization from I/O memory rejects repeated initialization, checks `NVRAM_MAGIC`, and copies the header-declared length into `nvram_buf`, clamping to the resource size and `NVRAM_SPACE - 1`. Initialization from physical memory maps the supplied flash window, calls `bcm47xx_nvram_find_and_copy()`, then unmaps.

`bcm47xx_nvram_find_and_copy()` scans possible flash sizes from `FLASH_MIN` upward and checks common NVRAM sizes at the end of each candidate flash window. If not found, it tries embedded offsets at 4096 and 1024 bytes. Once found, it copies from that offset. If no explicit early initialization happened, `bcm47xx_nvram_getenv()` and `bcm47xx_nvram_get_contents()` try `nvram_init()`, which reads the MTD partition named `nvram` when `CONFIG_MTD` is enabled.

Variable lookup starts after `struct nvram_header` and walks NUL-terminated `name=value` entries until the buffer end or a malformed entry. A name match requires exact length and contents before `=`, then the value is copied with `snprintf()`.

## Dependencies
The file uses memory-mapped I/O helpers, optional MTD access, string parsing, module exports, and `linux/bcm47xx_nvram.h`. The MTD fallback depends on a partition named `nvram` and is compiled conditionally under `CONFIG_MTD`.

## Integration Points
`bcm47xx_sprom.c` consumes `bcm47xx_nvram_getenv()` to synthesize SPROM data. Platform setup can call `bcm47xx_nvram_init_from_mem()` before ordinary drivers need NVRAM. Other Broadcom platform code can use the exported getenv, GPIO, and contents helpers.

## Risks
`nvram_buf` and `nvram_len` are global and not protected by locks; the design assumes one-time early initialization. `bcm47xx_nvram_is_valid()` casts an `__iomem` pointer to `struct nvram_header *` and reads directly, so access semantics rely on the mapped memory being safe for this use. `bcm47xx_nvram_copy()` trusts the header length after clamping and copies rounded-up 32-bit words. Lookup scans to the full static buffer size, so correct NUL termination is important. `bcm47xx_nvram_get_contents()` returns allocated memory that callers must free.

## Test/Build Signals
Build is controlled by `CONFIG_BCM47XX_NVRAM`. Runtime success is indicated by successful early init or MTD fallback, nonzero `nvram_len`, and correct `bcm47xx_nvram_getenv()` results for known keys. Negative tests should cover missing magic, repeated initialization (`-EEXIST`), no MTD partition, oversized header lengths, absent variables, and GPIO lookup misses.
