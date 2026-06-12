# Research: sources/linux/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.c

## Purpose
This file implements an AMD ACPI machine-check helper for SoundWire SDCA quirks. It identifies RT712 VB-capable peripheral configurations so ACP70 ACPI match entries can be conditionally selected.

## Important APIs/Data Structures
The exported function is `snd_soc_acpi_amd_sdca_is_device_rt712_vb(void *arg)` in namespace `SND_SOC_ACPI_AMD_SDCA_QUIRKS`. It expects `arg` to be a `struct sdw_amd_ctx *` and iterates `ctx->peripherals`.

## Control Flow
The helper returns false for a null context. Otherwise, it scans each discovered SoundWire peripheral and calls `sdca_device_quirk_match()` with `SDCA_QUIRKS_RT712_VB`; the first match returns true, and no match returns false.

## Dependencies
It depends on SoundWire AMD context types, SDCA quirk matching, ASoC ACPI declarations, and imports namespace `SND_SOC_SDCA`.

## Integration Points
`amd-acp70-acpi-match.c` uses this function as `.machine_check` for the RT712 VB link-address table. The header provides a disabled-configuration stub.

## Risks
The callback argument is intentionally not a traditional `snd_soc_acpi_mach` pointer, so misuse by generic ACPI code would fail or misread memory. The helper also assumes `ctx->peripherals` is valid when `ctx` is non-null.

## Test/Build Signals
Build requires SDCA support when the option is enabled and a working stub when disabled. Runtime signals include ACP70 RT712 VB machines being selected only when the peripheral quirk is present.
