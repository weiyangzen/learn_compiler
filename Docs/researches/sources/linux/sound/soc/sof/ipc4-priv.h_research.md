# Research: sources/linux/sound/soc/sof/ipc4-priv.h

## Purpose
`ipc4-priv.h` is the private cross-file contract for the SOF IPC4 implementation. It defines IPC4 firmware/library/module state, debug window constants, mtrace type selection, and function prototypes shared by loader, topology, PCM, mtrace, telemetry, and platform code.

## Important APIs/data structures
- Fixed DSP window indices: `SOF_IPC4_INBOX_WINDOW_IDX`, `SOF_IPC4_OUTBOX_WINDOW_IDX`, and `SOF_IPC4_DEBUG_WINDOW_IDX`.
- `enum sof_ipc4_mtrace_type` identifies supported firmware trace layouts.
- `struct sof_ipc4_fw_module` stores manifest module entry, optional module config table pointer, instance ID allocator, and private module data.
- `struct sof_ipc4_fw_library` stores one firmware/library image, name, ID, module count, and parsed module array.
- `struct sof_ipc4_fw_data` is the IPC4 device-private state: firmware manifest offset, library XArray, NHLT pointer, tracing config, stream/pipeline/library counts, context-save flags, platform library loader, Intel mic privacy callback, and pipeline state mutex.
- Declares operation tables: `ipc4_loader_ops`, `ipc4_tplg_ops`, `tplg_ipc4_control_ops`, `ipc4_pcm_ops`, and `ipc4_mtrace_ops`.
- Declares shared helpers for pipeline state, mtrace position, library reload, module lookup, widget lookup, CPC update, debug slot lookup, mic privacy, and pipeline-state stringification.

## Control flow
- This header has no executable control flow, but it defines the data passed across IPC4 compilation units.
- Loader code fills `fw_lib_xa`, module arrays, `max_libs_count`, `max_num_pipelines`, and trace capabilities.
- Topology code reads module/library data, assigns module instances, and uses `pipeline_state_mutex` indirectly through PCM trigger paths.
- PCM and mtrace code consume the firmware-data fields set by loader configuration queries.

## Dependencies
- Includes Linux IDR/IDA support, SOF IPC4 extended manifest and header definitions, and the SOF private device header.
- Requires consumers to include the concrete topology/register headers where forward-declared structures are dereferenced.

## Integration points
- `sdev->private` is expected to point at `struct sof_ipc4_fw_data` for IPC4 devices.
- Operation table declarations are the linkage points used by SOF core IPC dispatch.
- Platform-specific code provides `load_library` and optional `intel_configure_mic_privacy`.

## Risks
- Any mismatch in `sdev->private` initialization breaks nearly all IPC4 paths.
- Library/module lifetime is split across devm allocations, firmware requests, and XArray entries; consumers must not outlive device-managed storage.
- `pipeline_state_mutex` is documented as protecting triggers, reference counts, states, and deletion; missing this lock in state-changing code risks shared-pipeline races.
- The header exposes broad internal APIs, so changes must be coordinated across all IPC4 files.

## Test/build signals
- Build failures here tend to surface as missing operation tables or incomplete type usage across the IPC4 object files.
- Runtime smoke signals include successful firmware configuration query, topology module lookup by UUID, PCM trigger serialization, and mtrace initialization.
- Static checks should verify every declared operation table has exactly one definition and `sdev->private` users cast to the same struct.
