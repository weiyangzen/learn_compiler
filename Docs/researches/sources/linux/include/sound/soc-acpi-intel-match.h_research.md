# Research: sources/linux/include/sound/soc-acpi-intel-match.h

## Purpose
This header declares Intel ASoC ACPI machine-match tables for multiple platform generations and audio enumeration styles. It gives platform drivers a shared set of `snd_soc_acpi_mach` arrays to search.

## Important APIs and Data Structures
The file declares external `struct snd_soc_acpi_mach` arrays for Intel Broadwell through newer platforms, including Baytrail, Cherrytrail, Skylake, Kaby Lake, Broxton, Gemini Lake, Cannon Lake, Coffee Lake, Comet Lake, Ice Lake, Tiger Lake, Elkhart Lake, Jasper Lake, Alder Lake, Raptor Lake, Meteor Lake, Lunar Lake, Arrow Lake, Panther Lake, and Nova Lake. It also declares SoundWire-specific arrays for many of those platforms and a generic HDA codec-based table.

## Control Flow
Platform audio code selects the table matching the current Intel SoC family and passes it to ACPI machine matching. The selected table entry identifies the machine driver, firmware/topology names, quirks, link masks, or platform data used to instantiate the ASoC card.

## Dependencies
The header includes module, ACPI, and standard definition headers and depends on `struct snd_soc_acpi_mach` from `soc-acpi.h`. The actual arrays are defined in implementation files outside this header.

## Integration Points
It connects Intel platform drivers with the common ASoC ACPI matching layer. Separate SoundWire and HDA tables let enumeration-specific drivers choose matches appropriate for their bus topology.

## Risks
The arrays are declared non-const because some fields can be updated for platform data or machine operations. Callers must use the table matching the platform and bus mode, or they can bind the wrong machine driver/topology. Missing extern definitions surface as link failures.

## Test and Build Signals
Build signals include successful linking of platform drivers against the referenced table definitions. Runtime signals include correct ACPI match selection, expected machine driver name and topology for each Intel generation, and no fallback to unrelated HDA or SoundWire tables.
