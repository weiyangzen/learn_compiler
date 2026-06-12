# Research: sources/linux/sound/pci/oxygen/virtuoso.c

## Purpose
This file is the Asus Virtuoso/Xonar PCI driver front end. It registers supported Xonar PCI IDs and dispatches model detection to codec-family-specific helpers.

## Important APIs/Data Structures
The key data is `xonar_ids`, which lists Asus subsystem IDs and a broken-EEPROM fallback entry. Important functions are `get_xonar_model()`, `xonar_probe()`, and the `xonar_driver` `pci_driver`.

## Control Flow
On PCI probe, `xonar_probe()` checks the per-card module arrays and calls `oxygen_pci_probe()` with `xonar_ids` and `get_xonar_model()`. The resolver tries PCM179x, CS43xx, then WM87x6 model families in order and returns success after the first match.

## Dependencies
It depends on `xonar.h` for model resolver prototypes and on common Oxygen probe/PM/shutdown code. It also depends at link time on `xonar_pcm179x.o`, `xonar_cs43xx.o`, `xonar_wm87x6.o`, and helper objects listed in the Makefile.

## Integration Points
This file is the module-level integration point for multiple Xonar board implementations. It does not program codecs directly; it selects the `struct oxygen_model` used by the common library.

## Risks
Dispatch order matters if subsystem IDs overlap or EEPROM repair changes matching behavior. The referenced WM87x6 resolver is outside this work item but required by the module. A model helper returning an incorrect success would bind the wrong codec setup.

## Test/Build Signals
Build signal is successful `snd-virtuoso` linking with all model resolver symbols. Runtime signals include correct Xonar card naming and clean fallback behavior for broken EEPROM IDs.
