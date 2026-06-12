# Research: sources/linux/sound/soc/intel/common/sof-function-topology-lib.c

## Purpose

This file builds a list of separated SOF function topology files for SoundWire cards by inspecting card DAI links and validating that the derived firmware files exist.

## Important APIs and Data Structures

- `sof_sdw_get_tplg_files()` is the exported helper.
- `enum tplg_device_id` identifies SDCA jack, amp, mic, Intel PCH DMIC, and HDMI functions.
- `SDCA_DEVICE_MASK` groups SDCA device types, and `SOF_INTEL_PLATFORM_NAME_MAX` limits parsed platform names.

## Control Flow

The helper parses the platform token from `mach->sof_tplg_filename`, walks card prelinks, maps link names such as `SimpleJack`, `SmartAmp`, `SmartMic`, `dmic`, and `iDisp` to topology filename fragments, suppresses duplicate device types with a bitmask, builds file paths under the provided prefix, then calls `firmware_request_nowarn()` for each file.

## Dependencies

It depends on ASoC card/prelink iteration, firmware loading, `snd_soc_acpi_mach` parameters, and link-name conventions used by SOF/SoundWire machine drivers.

## Integration Points

SOF SoundWire cards can call this helper to request split topology files such as SDCA jack, amp, mic, DMIC, or HDMI sub-topologies before firmware topology loading.

## Risks

The mapping is string-name based, so renamed DAI links can stop matching. Unsupported DMIC counts are skipped. Missing firmware returns `0` after warning, which signals fallback rather than a hard failure. Callers must preallocate `tplg_files` storage.

## Test and Build Signals

Build signals are the exported `sof_sdw_get_tplg_files()` symbol. Runtime signals include debug logs showing DAI links and topology masks, warnings for unsupported DMIC counts, and warnings naming missing topology files.
