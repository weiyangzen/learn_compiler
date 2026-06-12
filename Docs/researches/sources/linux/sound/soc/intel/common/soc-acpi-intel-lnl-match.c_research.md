# Research: sources/linux/sound/soc/intel/common/soc-acpi-intel-lnl-match.c

## Purpose
This file provides Lunar Lake ACPI matches, with an empty direct machine table and a large SoundWire table for modern Realtek and Cirrus SDW/SDCA configurations.

## Important APIs/Data Structures
It exports `snd_soc_acpi_intel_lnl_machines` and `snd_soc_acpi_intel_lnl_sdw_machines`. SoundWire support includes endpoint/ADR/link tables for CS42L43, CS35L56, RT711/RT712/RT713/RT714/RT722, RT1318/RT1320, VB variants, and multi-link 3-in-1 layouts. Some entries use `snd_soc_acpi_intel_sdca_is_device_rt712_vb` as a `machine_check`.

## Control Flow
The direct table terminates immediately. SoundWire matching scans specific link-mask layouts and ADR arrays, selecting `sof_sdw` and an `sof-lnl-*` topology. Entries that represent RT712 VB-style devices run the SDCA machine check to decide whether to accept the match.

## Dependencies
It includes Intel ASoC ACPI match headers, SDW mockup/shared definitions where referenced, and the SDCA quirk header. It depends on the SDCA quirk module namespace when VB checks are used.

## Integration Points
The exported LNL arrays are linked into common matching. The SoundWire table integrates heavily with `sof_sdw` and the SDCA quirk helper from `soc-acpi-intel-sdca-quirks.c`.

## Risks
Modern SoundWire configurations are dense and order-sensitive; generic RVP or single-codec entries can shadow more specific multi-codec layouts if moved. VB machine checks depend on `sdw_intel_ctx` data being passed by the caller. Topology filenames must reflect exact link and codec combinations.

## Test/Build Signals
Build signals include exported LNL arrays and successful SDCA quirk symbol resolution/imports. Runtime signals include SoundWire peripheral enumeration producing the expected link masks, VB checks accepting only matching devices, and successful `sof-lnl-*` topology load.
