# Research: sources/linux/sound/soc/fsl/fsl_easrc.c

## Purpose

`fsl_easrc.c` implements the NXP enhanced ASRC ASoC driver. It exposes the eASRC as a CPU DAI for PCM playback/capture and as an ASRC memory-to-memory conversion engine, loading firmware coefficient tables and programming resampler, prefilter, FIFO, slot, DMA, IRQ, and runtime-power state.

## Important APIs/Data Structures

- ASoC controls: IEC958 channel-status controls, dither/validity switches, and per-context IEC958 bits-per-sample controls through `fsl_easrc_snd_controls`.
- Core setup helpers: `fsl_easrc_set_rs_ratio()`, `fsl_easrc_resampler_config()`, `fsl_easrc_prefilter_config()`, `fsl_easrc_config_slot()`, `fsl_easrc_config_context()`, `fsl_easrc_set_ctx_format()`, and `fsl_easrc_set_ctx_organziation()`.
- Context lifetime: `fsl_easrc_request_context()`, `fsl_easrc_release_context()`, `fsl_easrc_start_context()`, and `fsl_easrc_stop_context()`.
- PCM DAI entry points: `fsl_easrc_startup()`, `fsl_easrc_hw_params()`, `fsl_easrc_trigger()`, `fsl_easrc_hw_free()`, and `fsl_easrc_dai_probe()`.
- M2M hooks installed in `struct fsl_asrc`: prepare/start/stop, output length calculation, maxburst calculation, pair suspend/resume, ratio modulation, FIFO address, FIFO fill, and capability reporting.
- Local state is mostly in `struct fsl_easrc_priv` and per-pair `struct fsl_easrc_ctx_priv` from the header, plus the common `struct fsl_asrc`/`struct fsl_asrc_pair`.

## Control Flow

Probe allocates `struct fsl_asrc` and eASRC-private state, maps registers, initializes regmap, requests the IRQ, gets the memory clock, reads `fsl,asrc-rate`, `fsl,asrc-format`, and `firmware-name`, installs common ASRC callback hooks, enables runtime PM, registers the DAI component and common ASRC component, and initializes the M2M interface.

Runtime resume enables the memory clock, syncs regmap cache, loads firmware once per power cycle, programs global resampler coefficients, and restores any active pair coefficient memory. Runtime suspend switches regmap to cache-only, disables the memory clock, and clears the firmware-loaded flag so coefficient RAM is reloaded after power loss.

PCM `hw_params` requests a context, records input/output rate and format based on playback versus capture direction, programs input/output data format fields, calculates normalized rates and ratio registers, selects/writes prefilter coefficients, assigns context processor slots under the ASRC spinlock, sets FIFO watermarks, and programs FIFO interleaving. Trigger start enables FIFO watermark DMA and context run; trigger stop requests hardware run-stop, drains output FIFO samples, waits for `RUN_STOP_DONE`, then disables the context and DMA requests.

M2M preparation follows the same context programming path but uses pair-provided in/out rates and formats, small FIFO watermarks, and zero-fill init modes. M2M length calculation accounts for input fill latency, output miss samples, format widths, normalized ratio, and Q31 ratio modulation.

## Dependencies

The file depends on Linux firmware loading, regmap, runtime PM, clocks, IRQs, DMAengine PCM, ALSA SoC, GCD/rate math, and the common Freescale ASRC layer declared in `fsl_asrc_common.h`. It consumes the register definitions and firmware/private structures in `fsl_easrc.h`, and integrates with `imx-pcm.h` and `fsl_asrc_m2m_*` helpers.

## Integration Points

- Device tree compatible `fsl,imx8mn-easrc` binds the platform driver.
- `firmware-name` supplies the packed coefficient table consumed by `request_firmware()`.
- The driver registers both a DAI component named `fsl-easrc-dai` and the common `fsl_asrc_component`.
- DMA channel names are generated as `ctxN_rx`/`ctxN_tx`; FIFO register offsets are exported through common ASRC callbacks.
- IEC958 controls write context channel-status registers `CS0` through `CS5`.
- Runtime/system PM is coordinated with the M2M layer through `fsl_asrc_m2m_suspend()` and `fsl_asrc_m2m_resume()`.

## Risks

Coefficient firmware layout, magic values, interpolation scenario counts, and prefilter scenario selection are trusted after `request_firmware()`, so malformed firmware can break conversion setup. Context slot allocation uses shared prefilter memory accounting and must remain synchronized with context release. Ratio math uses fixed-point shifts and `do_div()`, making overflow and unsupported ratio edges important. Runtime suspend clears `firmware_loaded`; active contexts depend on resume correctly restoring ratio and coefficients. This snapshot also shows a duplicated `devm_kzalloc()` line in probe, which is a build/review signal to check before relying on this file.

## Test/Build Signals

Build coverage should include `CONFIG_SND_SOC_FSL_EASRC`, firmware loader support, common ASRC/M2M objects, runtime PM, and DMAengine PCM. Runtime signals include successful firmware request, no `resampler config failed` messages, accepted rates from the eASRC constraint list, correct PCM start/stop without `RUN STOP fail`, M2M conversions returning plausible output lengths, IEC958 control read/write success, and suspend/resume restoring coefficient RAM without conversion errors.
