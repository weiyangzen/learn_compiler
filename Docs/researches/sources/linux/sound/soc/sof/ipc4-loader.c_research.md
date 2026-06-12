# Research: sources/linux/sound/soc/sof/ipc4-loader.c

## Purpose
`ipc4-loader.c` handles IPC4 firmware manifest parsing, split-library loading, firmware configuration queries, dynamic module lookup by UUID, and manifest-derived CPC updates. It bridges firmware image metadata to runtime IPC4 module and library objects used by topology setup.

## Important APIs/data structures
- Exports `ipc4_loader_ops` with `.validate` and `.parse_ext_manifest`.
- Provides shared IPC4 functions declared in `ipc4-priv.h`: `sof_ipc4_complete_split_release()`, `sof_ipc4_query_fw_configuration()`, `sof_ipc4_reload_fw_libraries()`, `sof_ipc4_find_module_by_uuid()`, and `sof_ipc4_update_cpc_from_manifest()`.
- Uses `struct sof_ipc4_fw_data` for firmware-library XArray, loader callback, max library count, tracing capacity, pipeline count, and context-save flags.
- Uses `struct sof_ipc4_fw_library` and `struct sof_ipc4_fw_module` to store parsed manifest libraries and modules.
- Parses IPC4 extended manifest structures from `<sound/sof/ext_manifest4.h>`.

## Control flow
- `sof_ipc4_fw_parse_ext_man()` validates the extended manifest magic, locates the firmware binary header, records base firmware version, allocates module entries, copies manifest module data, links module config tables, and initializes each module instance IDA.
- `sof_ipc4_fw_parse_basefw_ext_man()` wraps parsing for `sdev->basefw.fw`, assigns library ID 0, and inserts it into `ipc4_data->fw_lib_xa`.
- `sof_ipc4_complete_split_release()` derives optional `openmodules` and `debug` library filenames from the base `.ri` firmware path and loads those libraries after base firmware boot.
- `sof_ipc4_load_library()` requests firmware, parses its manifest, fixes module IDs by encoding the library ID at bit offset 12, invokes the platform `load_library()` callback, and inserts the library into the XArray.
- `sof_ipc4_find_module_by_uuid()` searches loaded libraries first, then loads an external library named by UUID if the module is not found and the firmware library limit permits it.
- `sof_ipc4_query_fw_configuration()` sends IPC4 basefw parameter GETs for firmware and hardware configuration tuples, updating trace-log size, max libraries, max pipelines, context-save state, and Intel mic privacy callbacks.
- `sof_ipc4_reload_fw_libraries()` reloads non-base libraries after firmware restore when needed.
- `sof_ipc4_update_cpc_from_manifest()` selects a CPC value matching the chosen IBS/OBS in a module config table, falling back to debug diagnostics if no match exists.

## Dependencies
- Depends on SOF IPC ops, firmware request APIs, XArray, IDA, IPC4 header macros, SOF extended manifest definitions, and trace events.
- Depends on platform code to set `ipc4_data->manifest_fw_hdr_offset` and provide `ipc4_data->load_library` where library loading is supported.
- Consumed by topology code that resolves module UUIDs and updates CPC in module base configs.

## Integration points
- `ipc4_loader_ops` plugs into SOF firmware loader infrastructure.
- Dynamic module lookup is called during IPC4 topology widget setup.
- Firmware configuration query feeds mtrace initialization, pipeline-list allocation, context save/restore behavior, and library-loading policy.
- Split-release completion is intended to run after base firmware boot and before topology references optional modules.

## Risks
- Manifest parsing relies on careful size checks; malformed offsets or duplicate/missing config entries can prevent boot or produce missing CPC data.
- Library IDs are encoded into module IDs, so exceeding the shift/mask assumptions or loading duplicate IDs would break module addressing.
- If `max_libs_count` is missing, the code defaults to 1, disabling dynamic external libraries.
- Optional split libraries are silently ignored if absent, so missing module UUIDs may only surface later during topology setup.
- In the inspected source, a duplicated `trace_sof_ipc4_fw_config()` line appears in the max-libraries case, which is a build/syntax risk if not an artifact.

## Test/build signals
- Build with IPC4 loader support catches manifest struct and callback-table mismatches.
- Boot logs should show loaded firmware/library versions, valid max pipeline count, and expected trace-log size.
- Tests should cover base-only firmware, split firmware with either optional library missing, UUID-triggered library loading, invalid manifests, max library exhaustion, and CPC lookup with matching and missing IBS/OBS entries.
