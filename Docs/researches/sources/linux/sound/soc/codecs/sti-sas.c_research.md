# Research: sources/linux/sound/soc/codecs/sti-sas.c

## Purpose

`sti-sas.c` is an ASoC platform codec driver for STMicroelectronics STi SAS audio glue. It controls analog DAC standby/mute and SPDIF bi-phase formatter bits stored in a syscon register bank, exposes SPDIF and analog output DAIs, validates MCLK-to-sample-rate ratios, and initializes low-power idle state at probe/resume.

## Important APIs and Data Structures

- `struct sti_dac_audio` and `struct sti_spdif_audio` hold the shared syscon regmap and per-output MCLK values; DAC also owns a virtual regmap.
- `struct sti_sas_dev_data` carries per-compatible regmap config and DAC DAI ops.
- `struct sti_sas_data` is the platform driver context shared by component and DAI callbacks.
- `stih407_sas_reg_defaults[]` and `stih407_sas_regmap` provide a 32-bit virtual regmap over the syscon-backed SAS registers.
- `sti_sas_read_reg()` and `sti_sas_write_reg()` bridge virtual regmap operations to the real syscon regmap.
- `sti_sas_dai[]` exposes `sas-dai-spdif-out` and `sas-dai-dac`.

## Control Flow

Platform probe allocates driver state, resolves compatible data for `st,stih407-sas-codec`, creates a virtual regmap, looks up the shared `st,syscfg` syscon regmap, assigns DAC DAI ops, stores driver data, and registers the component plus DAIs. Component probe and PM resume call `sti_sas_init_sas_registers()`, which disables SPDIF bi-phase formatting and places the DAC in analog standby, digital standby, and softmute.

SPDIF set_fmt and DAC set_fmt only accept codec bit/frame clock consumer mode. SPDIF trigger enables bi-phase formatting on start or pause release, and disables it before stop, suspend, pause push, or resume paths that should not leave the formatter active. `sti_sas_set_sysclk()` records MCLK for each DAI; `sti_sas_prepare()` validates that SPDIF uses MCLK/FS 128 and analog DAC uses MCLK/FS 256.

## Dependencies

The file depends on platform devices, OF matching, syscon regmap lookup, regmap cache helpers, ASoC component/DAI/DAPM APIs, and reset/syscon-related platform infrastructure. The actual hardware registers are in a system configuration block rather than an I2C/SPI codec.

## Integration Points

The key integration points are OF compatible `st,stih407-sas-codec`, the `st,syscfg` phandle, ASoC DAI names `sas-dai-spdif-out` and `sas-dai-dac`, and DAPM widgets/routes for the DAC output path.

## Risks

The file mutates the static `sti_sas_dai[STI_SAS_DAI_ANALOG_OUT].ops` at probe time, so additional compatibles must keep this shared DAI array usage in mind. Prepare rejects streams if machine drivers do not provide MCLK via `set_sysclk()` or provide an unexpected ratio. SPDIF trigger sequencing is required to avoid a stalled bi-phase formatter before CPU DAI stop.

## Test and Build Signals

Build signals are successful compilation with platform, OF, syscon, regmap, and ASoC support. Runtime signals include successful syscon lookup, component probe initializing idle states, accepted DAI format in consumer-clock mode, rejected invalid MCLK ratios, SPDIF formatter enable/disable on triggers, and DAC softmute toggling through mute callbacks.
