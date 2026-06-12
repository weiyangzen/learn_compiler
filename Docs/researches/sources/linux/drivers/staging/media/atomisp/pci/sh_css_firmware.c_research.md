# Research: sources/linux/drivers/staging/media/atomisp/pci/sh_css_firmware.c

## Purpose
`sh_css_firmware.c` parses a loaded CSS firmware image, validates its header enough for driver use, splits it into SP and ISP blob descriptors, copies SP firmware code into kernel memory, and exposes the selected firmware version and blob-loading helpers.

## Important APIs/Data Structures
Key exported state is `sh_css_sp_fw`, `sh_css_blob_info`, and `sh_css_num_binaries`. Internal state includes `struct firmware_header`, `struct fw_param`, `firmware_header`, `fw_minibuffer`, and `FW_rel_ver_name`. Important functions are `sh_css_get_fw_version()`, `sh_css_load_blob_info()`, `sh_css_check_firmware_version()`, `sh_css_load_firmware()`, `sh_css_unload_firmware()`, and `sh_css_load_blob()`.

## Control Flow
`sh_css_load_firmware()` checks the top-level file header, records the release string, calls `sh_css_check_firmware_version()`, allocates ISP blob descriptors and a per-binary cleanup table, then iterates all binaries. Each binary is parsed by `sh_css_load_blob_info()`, bounds-checked against the firmware size, logged by firmware type, and dispatched: binary zero must be SP firmware and is copied by `setup_binary()`, while later binaries must be ISP firmware and are stored in `sh_css_blob_info`. `sh_css_unload_firmware()` walks `fw_minibuffer` to free duplicated names, copied code, and copied offset tables before clearing global state.

## Dependencies
This file uses Linux allocation/string APIs (`kmalloc`, `kzalloc_objs`, `kstrdup`, `vmalloc`, `kvfree`, `memcpy`, `strcmp`, `strscpy`), HMM allocation/store for DDR blob copies, and CSS headers for firmware metadata (`ia_css_fw_info`, `ia_css_blob_descr`, `ia_css_memory_offsets`). It depends on `IS_ISP2401`, `NUM_OF_SPS`, `SP_FIRMWARE`, `ISP_PMEM_WIDTH_LOG2`, and parameter-class constants from the local CSS headers.

## Integration Points
The parsed SP firmware metadata is used by SP/MMU control paths, while ISP blobs are consumed by binary selection and ISP-stage construction. `sh_css_load_blob()` is the bridge from host memory blobs to HMM/DDR memory for firmware execution. Firmware version state is exposed for diagnostics through `sh_css_get_fw_version()`.

## Risks
`sh_css_check_firmware_version()` logs version mismatches but currently returns `false`, so incompatible firmware can still load. Several error paths in `sh_css_load_firmware()` return without unwinding allocations already made in the same call, relying on a later unload path. The loader trusts many offsets from firmware after limited sanity checks; malformed offset tables can cause invalid reads before all bounds are proven.

## Test/Build Signals
Build signals include correct definitions for firmware ABI structs and firmware-type enums. Runtime validation should cover firmware with one SP binary and one or more ISP binaries, invalid header sizes, mismatched versions, bad blob sizes, PMEM alignment failures, and unload after partial or complete load. The file itself contains no standalone tests.
