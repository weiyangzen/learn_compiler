# Research: sources/linux/sound/soc/codecs/wm_adsp.c

## Purpose

`wm_adsp.c` is the shared ALSA SoC support layer for Wolfson/Cirrus DSP blocks. It bridges `cs_dsp` firmware loading and control discovery into ALSA controls, DAPM power events, firmware-selection controls, compressed capture streams, host-buffer parsing, and fatal-error notification.

## Important APIs/Data Structures

- `wm_adsp_fw_text` and `wm_adsp_fw` map firmware IDs to user-visible names, firmware filename stems, compressed-stream capabilities, capture direction, and voice-trigger behavior.
- `struct wm_coeff_ctl` wraps `cs_dsp_coeff_ctl` entries as ALSA controls, including byte controls, TLV callbacks for large controls, and acknowledged integer controls.
- `struct wm_adsp_fw_file` and `struct wm_adsp_fw_files` track requested `.wmfw` and coefficient `.bin` firmware plus allocated filenames.
- Host-buffer data structures include `wm_adsp_buffer`, `wm_adsp_buffer_region`, `wm_adsp_host_buf_coeff_v1`, `wm_adsp_compr_buf`, and `wm_adsp_compr`.
- Exported lifecycle APIs include `wm_adsp1_init()`, `wm_adsp2_init()`, `wm_halo_init()`, `wm_adsp_power_up()`, `wm_adsp_power_down()`, `wm_adsp_run()`, `wm_adsp_stop()`, `wm_adsp_hibernate()`, and DAPM event helpers.
- Exported compressed APIs include `wm_adsp_compr_open()`, `wm_adsp_compr_free()`, `wm_adsp_compr_set_params()`, `wm_adsp_compr_get_caps()`, `wm_adsp_compr_trigger()`, `wm_adsp_compr_handle_irq()`, `wm_adsp_compr_pointer()`, and `wm_adsp_compr_copy()`.

## Control Flow

- Firmware selection controls read/write `dsp->fw`; writes are rejected while the DSP is booted or compressed streams are open.
- Firmware requests build normalized filenames from `part`, DSP/fwf name, firmware stem, optional `system_name`, optional ALSA/name suffix, and file type. The search order tries system-qualified files under `cirrus/`, then legacy unqualified files, then generic `cirrus/` files.
- DSP init functions set `cs_dsp.client_ops`, initialize the concrete ADSP/Halo core, initialize compressed/buffer lists, and configure boot work where needed.
- DAPM events request firmware, power cores up/down, queue preload boot work, run/stop DSP execution, or disable preloader pins.
- `wm_adsp_control_add()` names discovered firmware controls based on WMFW version, region name, algorithm ID, firmware name, and optional subname, then schedules work to add the ALSA control.
- Compressed capture open validates firmware capability and stream direction, enforces one stream per DAI name, and stores stream private data.
- On DSP post-run, host buffers are parsed from enabled host-buffer coefficient controls or from legacy algorithm XM fields; post-stop frees buffers and clears fatal error.
- IRQ handling checks buffer errors, updates available data from DSP read/write indices, wakes compressed streams, and returns a voice-trigger code for supported firmware on the expected IRQ count.
- Copy reads capture data from one or more DSP memory regions, removes DSP padding, writes back the read index, copies to userspace, and updates `copied_total`.

## Dependencies

- `linux/firmware/cirrus/cs_dsp.h` and `wmfw.h` provide DSP core, firmware parsing, memory-region, coefficient, and data-word access APIs.
- ALSA SoC controls, DAPM, compressed audio, PCM, TLV, and component APIs.
- Kernel firmware loader, workqueues, debugfs, lists, mutexes, and user-copy helpers.
- KUnit static stubs and visibility annotations are compiled in for testable firmware request functions when KUnit is enabled.

## Integration Points

- Codec drivers embed `struct wm_adsp` instances and use macros from `wm_adsp.h` to expose DAPM widgets and firmware controls.
- Codec component probe/remove paths call `wm_adsp2_component_probe()` and `wm_adsp2_component_remove()` for component binding and debugfs.
- Firmware files are loaded from legacy names and from `cirrus/` paths using the naming convention implemented here.
- ALSA compressed capture paths rely on this file for firmware capability reporting, stream setup, buffer IRQ servicing, pointer reporting, and data copy.
- Bus-error and watchdog IRQ handlers delegate to `cs_dsp` and wake compressed streams through fatal-error handling.

## Risks

- Firmware filename normalization and fallback ordering are user-visible ABI; small changes can select a different file.
- `wm_adsp_power_up()` enforces `bin_mandatory` only after optional firmware request, so missing coefficient files affect power-up differently from search success.
- ALSA controls are added asynchronously by workqueue; control removal must cancel work before freeing backing memory.
- Host-buffer parsing assumes firmware-published pointers and version fields are valid; bad firmware can produce `-EIO`, `-EINVAL`, or missing compressed capture.
- Compressed capture is capture-only for the currently declared capabilities; playback copy returns `-ENOTSUPP`.
- Data movement and IRQ state are protected by `cs_dsp.pwr_lock`; bypassing that lock would race DSP shutdown, fatal errors, and userspace reads.

## Test/Build Signals

- Build signal includes successful linkage against `FW_CS_DSP` namespace imports and ALSA compressed APIs.
- KUnit coverage is provided by `wm_adsp_fw_find_test.c` for firmware filename lookup and normalization behavior.
- Runtime signals include firmware request logs, successful `cs_dsp_power_up()`, generated ALSA controls, host-buffer discovery, compressed capability reporting, and fragment elapsed notifications on IRQ.
- Error-path validation should cover missing firmware, optional WMFW with bin-only load, missing mandatory bin, unsupported compressed params, DSP fatal error, and host-buffer wrap-around reads.
