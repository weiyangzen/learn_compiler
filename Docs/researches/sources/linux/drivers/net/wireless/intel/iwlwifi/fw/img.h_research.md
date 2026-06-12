# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/img.h

## Purpose
`img.h` defines in-memory firmware image and capability structures used after firmware files are parsed. It also provides helpers for feature bits, image selection, paging constants, debug state, and firmware assert IDs.

## Important APIs/data structures
- `enum iwl_ucode_type` identifies regular, init, WoWLAN, and usniffer images.
- `struct iwl_ucode_capabilities` stores parsed flags, capabilities, command versions, BIOS command tables, and limits.
- `struct fw_desc` and `struct fw_img` represent firmware sections and paging requirements.
- Paging constants define 4 KiB pages, 8-page/32 KiB blocks, and max paging image size.
- `struct iwl_fw_paging` tracks DMA-backed paging blocks.
- `struct iwl_fw_dbg` stores parsed debug destination/config/trigger/memory TLVs.
- `struct iwl_fw` aggregates all firmware images, version strings, capabilities, calibration, debug, dump exclusion, and embedded PNVM data.
- Inline helpers include `fw_has_api()`, `fw_has_capa()`, `iwl_get_ucode_image()`, `iwl_fw_dbg_conf_usniffer()`, and debug-mode string lookup.

## Control flow
Most logic is feature selection through inline checks. Runtime code asks `fw_has_api()` or `fw_has_capa()` before sending optional commands, selects a firmware image with `iwl_get_ucode_image()`, and uses `struct fw_img`/paging constants when loading paged CPU2 images.

## Dependencies
- Includes debug TLV API definitions, NVM/regulatory API definitions, firmware file definitions, and error dump definitions.
- Depends on Linux DMA/page types via users of `struct iwl_fw_paging`.

## Integration points
- `paging.c` consumes `struct fw_img`, section offsets, and paging constants.
- `dbg.c` consumes `struct iwl_fw_dbg`, dump masks, and debug config/trigger arrays.
- `pnvm.c` reads embedded PNVM pointers from `struct iwl_fw`.
- `init.c`, `regulatory.c`, and command senders use `fw_has_api()`/`fw_has_capa()` and command version lookups.

## Risks
- Capability bitmaps must be sized to `NUM_IWL_UCODE_TLV_API/CAPA`; parser/count mismatches can cause out-of-range feature tests.
- `struct iwl_fw` is broad shared state; changes affect loading, runtime command gating, debug, regulatory, and dump paths.
- Paging constants are tied to firmware command ABI and allocation assumptions; changing them requires firmware coordination.

## Test/build signals
- Build should cover consumers across paging, PNVM, debug, and regulatory code.
- Firmware-loading tests should verify all image types, embedded PNVM, debug TLV arrays, and command version arrays are populated as expected.
- Runtime feature regressions often appear as unsupported commands being sent or optional flows silently disabled.
