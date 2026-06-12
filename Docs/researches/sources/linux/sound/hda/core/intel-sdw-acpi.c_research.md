# Research: sources/linux/sound/hda/core/intel-sdw-acpi.c

## Purpose
`intel-sdw-acpi.c` discovers Intel SoundWire controllers and enabled links from ACPI firmware under the HDAS scope. It produces an `sdw_intel_acpi_info` record that later SoundWire probe/startup code consumes.

## Important APIs/Data Structures
The file exports `sdw_intel_acpi_scan()` in namespace `SND_INTEL_SOUNDWIRE_ACPI`. It fills `struct sdw_intel_acpi_info` fields such as `handle`, `count`, and `link_mask`. Module parameters `sdw_link_mask` and `sdw_ctrl_addr` constrain enabled links and controller address matching.

## Control Flow
`sdw_intel_acpi_scan()` walks ACPI devices under the supplied parent at depth two. The callback filters devices by `_ADR` high bits matching the SoundWire link type and by the configured controller address. Once found, `sdw_intel_scan_controller()` reads `mipi-sdw-manager-list` or falls back to `mipi-sdw-master-count`, validates the link count, and then checks each link's child node for an `intel-quirk-mask` disable bit.

## Dependencies
The implementation depends on ACPI namespace walking, firmware-node property APIs, SoundWire Intel definitions, bitfield helpers, and module infrastructure.

## Integration Points
Intel DSP driver selection and SoundWire controller drivers call this helper to determine whether SoundWire links are available and which links should be enabled. `intel-dsp-config.c` uses the scan result to select SOF on platforms where SoundWire presence requires it.

## Risks
Firmware property names and `_ADR` encoding are strict. Missing `mipi-sdw-master-count`, disabled link subproperties, or a controller address mismatch results in `-ENODEV`/`-EINVAL`. The helper does not validate hardware capabilities at scan time because SoundWire IP may be unpowered.

## Test/Build Signals
Build requires SoundWire Intel headers and ACPI support. Runtime signals include debug logs for masked or firmware-disabled links, errors on missing count properties, and a nonzero `link_mask` on systems with SoundWire codecs.
