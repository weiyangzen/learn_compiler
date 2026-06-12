# Research: sources/linux/sound/soc/sof/intel/hda-probes.c

## Purpose
This file provides the HDA host-side implementation for SOF probe/compressed streams. It lets the SOF probes client reserve an HDA DMA stream, configure it for compressed capture, start/stop it, expose copied-byte position, and register/unregister the client operations.

## Important APIs and Data Structures
- `hda_probes_ops` is a `struct sof_probes_host_ops` table with startup, shutdown, set_params, trigger, and pointer callbacks.
- `hda_probes_register()` and `hda_probes_unregister()` publish the probes client named `"hda-probes"`.
- `hda_compr_get_stream()` retrieves the `hdac_ext_stream` from `snd_compr_stream.runtime->private_data`.
- Startup returns the selected HDA `stream_tag` to the caller.

## Control Flow
Startup obtains a host DMA stream with `hda_dsp_stream_get()`, resets `curr_pos`, binds the compressed stream to the HDA stream, stores private data, and returns the stream tag. Set-params derives a default S32 physical bit width, computes the HDA format from sample rate and output channel count, sets buffer and fragment sizes, and delegates hardware programming to `hda_dsp_stream_hw_params()`. Trigger directly calls `hda_dsp_stream_trigger()`. The threaded HDA stream interrupt path updates `curr_pos` for compressed streams, and the pointer callback returns that total and a rate derived from the DAI capture capabilities. Shutdown releases the stream and clears bindings.

## Dependencies
The implementation depends on the SOF client framework, SOF probe client API, ALSA compressed-stream objects, and common HDA stream/format helpers from `hda.h` and `hda-stream.c`. It imports the `SND_SOC_SOF_CLIENT` namespace.

## Integration Points
`hda_register_clients()` in `hda.c` calls `hda_probes_register()`, and `hda_unregister_clients()` calls the unregister helper. The HDA stream IRQ logic in `hda-stream.c` recognizes `hstream->cstream` and updates compressed fragment progress, making this file part of a cross-file compressed-capture path.

## Risks
The pointer callback assumes `dai->driver->capture.rates` maps cleanly to one sampling rate, which may be ambiguous for multi-rate capability masks. Error handling in startup and set_params depends on the caller invoking shutdown for partially configured streams. Format construction assumes output channel count is nonzero and uses S32_LE because compressed params do not carry bit depth.

## Test and Build Signals
Build signals include successful client namespace imports and availability of SOF probe client headers. Runtime tests should exercise probe client registration, compressed capture startup/set_params/trigger/shutdown, stream exhaustion returning `-EBUSY`, and monotonic copied-byte reporting through `snd_compr_fragment_elapsed()`.
