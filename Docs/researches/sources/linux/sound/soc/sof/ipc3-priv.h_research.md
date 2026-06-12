# Research: sources/linux/sound/soc/sof/ipc3-priv.h

## Purpose
This private header declares IPC3 operation tables, shared IPC3 firmware-ready helpers, dtrace helpers, RX work entry point, and inline wrappers for platform-specific dtrace host callbacks.

## Important APIs/data structures
Extern declarations expose `ipc3_pcm_ops`, `ipc3_tplg_ops`, `tplg_ipc3_control_ops`, `ipc3_loader_ops`, and `ipc3_dtrace_ops`. Helper declarations include `sof_ipc3_get_ext_windows()`, `sof_ipc3_get_cc_info()`, `sof_ipc3_validate_fw_version()`, `ipc3_dtrace_posn_update()`, and `sof_ipc3_do_rx_work()`. Inline wrappers are `sof_dtrace_host_init()`, `sof_dtrace_host_release()`, and `sof_dtrace_host_trigger()`.

## Control flow
The inline dtrace wrappers fetch the platform DSP ops from `sdev->pdata->desc->ops`, call `trace_init`, `trace_release`, or `trace_trigger` when present, and otherwise return success. The header otherwise defines link-time contracts consumed by IPC3 implementation files.

## Dependencies
The header includes `sof-priv.h` for SOF core structures and relies on `struct snd_dma_buffer` plus IPC trace parameter types being visible through included SOF headers. It depends on platform descriptors carrying valid ops pointers.

## Integration points
All IPC3 implementation files include this header to share operation table declarations without exporting them globally through public headers. Dtrace code uses the inline wrappers to integrate generic IPC3 trace setup with platform DMA/stream mechanisms.

## Risks
The wrappers silently succeed when platform trace callbacks are absent; this is acceptable for some hardware but can hide missing trace plumbing if firmware expects host setup. Since this is private IPC3 glue, signature drift across implementation files causes build failures.

## Test/build signals
Build success confirms all IPC3 ops objects and helper implementations match the declarations. Runtime validation is indirect through IPC3 init finding all mandatory ops, firmware ready parsing working, RX dispatch functioning, and dtrace callbacks behaving on platforms that implement them.
