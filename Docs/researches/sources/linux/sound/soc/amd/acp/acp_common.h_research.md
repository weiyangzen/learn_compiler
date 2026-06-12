# Research: sources/linux/sound/soc/amd/acp/acp_common.h

## Purpose
This header defines common ACP PCI revision IDs shared across the ACP driver subset.

## Important APIs/Data Structures
It provides preprocessor constants for `ACP_RN_PCI_ID`, `ACP_VANGOGH_PCI_ID`, `ACP_RMB_PCI_ID`, `ACP63_PCI_ID`, `ACP70_PCI_ID`, `ACP71_PCI_ID`, and `ACP72_PCI_ID`.

## Control Flow
There is no runtime control flow. Other files use these constants in switch statements, revision validation, and revision-specific register/DMA decisions.

## Dependencies
The header has no external includes and is included by `amd.h` and `acp-mach.h`.

## Integration Points
PCI probing, generation platform drivers, PCM DMA setup, PDM address selection, ACPI machine data, and SoundWire helpers all use these revision constants to choose behavior.

## Risks
Changing numeric values breaks revision detection throughout the ACP stack. Adding a new revision requires coordinated updates in PCI probe, platform drivers, DMA mapping, ACPI tables, and SoundWire pin helpers.

## Test/Build Signals
Build validation is successful inclusion by the ACP subset. Runtime validation is indirect through correct probe selection for each ACP revision.
