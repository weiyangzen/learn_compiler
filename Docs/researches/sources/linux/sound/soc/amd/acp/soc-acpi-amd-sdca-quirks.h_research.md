# Research: sources/linux/sound/soc/amd/acp/soc-acpi-amd-sdca-quirks.h

## Purpose
This header declares or stubs the AMD SDCA ACPI machine-check helper used by ACP SoundWire match tables.

## Important APIs/Data Structures
It exposes `snd_soc_acpi_amd_sdca_is_device_rt712_vb(void *arg)`. When `CONFIG_SND_SOC_ACPI_AMD_SDCA_QUIRKS` is disabled, it provides an inline stub returning `false`.

## Control Flow
The header has conditional compile-time flow only. Enabled builds call the implementation in `soc-acpi-amd-sdca-quirks.c`; disabled builds compile out RT712 VB matching by returning false.

## Dependencies
It depends on Kconfig symbol visibility through `IS_ENABLED()` and on callers including appropriate bool definitions from kernel headers.

## Integration Points
`amd-acp70-acpi-match.c` includes this header for the RT712 VB `.machine_check` callback. The stub allows that table to compile regardless of whether SDCA quirk support is built.

## Risks
Disabled builds will never match the RT712 VB machine-check entry. Because the argument type is `void *`, compile-time type safety is limited.

## Test/Build Signals
Build should pass with SDCA quirks enabled and disabled. Runtime validation is that ACP70 RT712 VB matching is gated as expected by the Kconfig setting and peripheral quirk data.
