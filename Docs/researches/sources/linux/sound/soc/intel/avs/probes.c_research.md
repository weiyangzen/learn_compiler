# Research: sources/linux/sound/soc/intel/avs/probes.c

## Purpose
`probes.c` implements the AVS compressed-capture component used for debug probe extraction. It creates a standalone firmware probe module, attaches it to an HDA host input stream, routes probe points, manages a circular DMA buffer, and exposes data through ALSA compressed stream operations.

## Important APIs/data structures
- `avs_register_probe_component()` registers the probe compressed component and its CPU DAI.
- `avs_dsp_init_probe()` creates the firmware probe module with `struct avs_probe_cfg`.
- `avs_dsp_delete_probe()` deletes the single probe module instance.
- Compressed DAI callbacks are `avs_probe_compr_open()`, `avs_probe_compr_free()`, `avs_probe_compr_set_params()`, `avs_probe_compr_trigger()`, `avs_probe_compr_pointer()`, and `avs_probe_compr_copy()`.
- Uses `struct avs_probe_dma`, `struct avs_probe_point_desc`, `union avs_connector_node_id`, and `AVS_PROBE_MOD_UUID` from the IPC ABI.

## Control flow
- Open allows only one extractor stream, assigns an HDA host stream, resets current position, and stores it in compressed runtime private data.
- Set-params allocates compressed DMA pages, derives HDA format from compressed params, programs the HDA stream, disables D0ix if this is the first probe stream, initializes the firmware probe module, and increments the probe stream count.
- Trigger starts or stops the HDA stream under the HDA bus register lock for START/PAUSE_RELEASE/RESUME and STOP/PAUSE_PUSH/SUSPEND.
- Pointer reports copied bytes from the HDA stream current position and a fixed capture rate derived from the DAI capture capabilities.
- Copy handles wrap-around from the circular DMA buffer and copies bytes to user space.
- Free disconnects probe points associated with the extractor node, deletes the probe module when the last stream closes, re-enables D0ix, cleans/releases the HDA stream, frees compressed pages, and clears `adev->extractor`.

## Dependencies
- Depends on ALSA compressed stream, HDA core/extended stream, ASoC component/DAI APIs, `avs.h`, `debug.h`, and `messages.h`.
- Uses IPC probe helpers from `messages.c` and module metadata helpers from `utils.c`.
- Uses DSP helpers for module init/delete and D0ix enable/disable.

## Integration points
- Registered as a separate ASoC component named `avs-probe-compr`.
- Shares HDA host stream infrastructure with PCM but stores its stream in `adev->extractor`.
- Debug tooling can connect/disconnect firmware probe points through the probe IPC APIs while extraction is active.

## Risks
- Only one extractor is allowed; concurrent opens return `-EEXIST`.
- Probe module lifetime and `num_probe_streams` must stay balanced or D0ix can remain disabled.
- The cleanup path attempts best-effort disconnects and continues through stream cleanup, so firmware probe routing failures may leave stale firmware-side state.
- `copy_to_user()` return accounting returns partial counts; callers must handle short reads.
- Negative module lookup or IPC errors must be converted consistently with `AVS_IPC_RET()` where appropriate.

## Test/build signals
- Build requires compressed-audio and HDA/ASoC support enabled for this component path.
- Runtime tests should open one compressed capture stream, set 48 kHz params, trigger start/stop, read data across DMA wrap, and close cleanly.
- D0ix debug or PM traces should show probing disables D0ix only while probe streams are active.
- Firmware IPC logs should show probe init, point disconnect, and module delete without leaks.
