# Research: sources/linux/drivers/remoteproc/qcom_pil_info.c

## Purpose
This file stores Qualcomm Peripheral Image Loader relocation information in a reserved IMEM region for post-mortem crash analysis. Each loaded image can publish its name, base address, and size into a fixed table.

## Important APIs/data structures
`struct pil_reloc` stores the mapped relocation table base and number of entries. `_reloc` is the global table state protected by `pil_reloc_lock`. The table layout is defined by `PIL_RELOC_NAME_LEN` and `PIL_RELOC_ENTRY_SIZE`: an 8-byte image name, 64-bit little-endian base, and 32-bit little-endian size. The exported API is `qcom_pil_info_store()`.

## Control flow
`qcom_pil_info_store()` locks the global mutex, lazily initializes the table with `qcom_pil_info_init()`, searches for an existing image entry or the first empty slot, writes the image name if new, and writes base/size fields. Initialization finds the `qcom,pil-reloc-info` DT node, converts its first address resource, maps it, clears the region, and computes entry count. Module exit unmaps the table.

## Dependencies
The implementation depends on OF address parsing, `ioremap()`, MMIO accessors, mutexes, module exit handling, and the declaration in `qcom_pil_info.h`.

## Integration points
Qualcomm remoteproc loader drivers call `qcom_pil_info_store()` after loading an image so firmware/debug tools can locate memory used by co-processor firmware. Device tree must provide a `qcom,pil-reloc-info` compatible memory region.

## Risks
Initialization clears the whole relocation region the first time it maps it, so previous records disappear. Image names are truncated to eight bytes and compared only across that length. The base is written as two 32-bit writes because odd entries may only be 4-byte aligned. If no DT region exists, callers get `-ENOENT` and must tolerate missing post-mortem metadata.

## Test/build signals
Build with Qualcomm PIL info support and OF address APIs. Runtime signals include successful mapping of the relocation region, table clearing once, entry reuse for repeated image names, warning on insufficient slots, and correct unmap on module exit.
