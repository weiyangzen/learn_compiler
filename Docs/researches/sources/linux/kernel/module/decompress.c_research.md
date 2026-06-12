# Research: sources/linux/kernel/module/decompress.c

## Purpose
This file implements in-kernel decompression of compressed module files. It supports exactly one configured compression algorithm at build time and presents the decompressed module as a vmapped buffer in `load_info`.

## Important APIs/Data Structures
Key internal APIs are `module_decompress()`, `module_decompress_cleanup()`, `module_extend_max_pages()`, and `module_get_next_page()`. Algorithm-specific helpers are selected as `MODULE_DECOMPRESS_FN`: gzip, xz, or zstd. The implementation stores decompressed pages in `load_info.pages`, `max_pages`, `used_pages`, `hdr`, and `len`; under stats it records `compressed_len`.

## Control Flow
`module_decompress()` preallocates a page pointer array sized from the compressed input, runs the selected decompressor into highmem pages, vmaps the used pages into `info->hdr`, and sets `info->len`. On any error, it calls cleanup. Each decompressor validates the file signature, initializes its backend state, streams output page by page, and returns the decompressed byte count. `module_decompress_cleanup()` unmaps `info->hdr`, frees pages, and resets page bookkeeping.

## Dependencies
The file depends on highmem mapping, page allocation, vmalloc/vmap, kobjects/sysfs, and one of zlib, xz, or zstd selected by `CONFIG_MODULE_COMPRESS_*`. Sysfs integration depends on `CONFIG_SYSFS`.

## Integration Points
`init_module_from_file()` in `main.c` invokes `module_decompress()` when `MODULE_INIT_COMPRESSED_FILE` is passed. `free_copy()` delegates to `module_decompress_cleanup()` for compressed files. With sysfs enabled, a `compression` attribute is added under the module kset.

## Risks
Malformed compressed input must not overrun buffers or leak pages. zstd window-size validation is important for memory control. Cleanup must handle partially decompressed streams. The build must not enable `CONFIG_MODULE_DECOMPRESS` without a matching compression backend.

## Test/Build Signals
Build-time selection is visible through `MODULE_COMPRESSION` and the compiled backend. Runtime failures log messages such as “not a gzip compressed module” or decompression status errors. Successful compressed `finit_module()` paths prove decompression, LSM post-read hooks, and ELF loading interoperate.
