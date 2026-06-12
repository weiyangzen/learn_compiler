# Research: sources/linux/drivers/media/pci/mantis/mantis_vp1041.h

## Purpose
This header publishes the board identity constants and exported hardware configuration for one Mantis PCI board family.

## Important APIs/Data Structures
It defines `MANTIS_VP_1041_DVB_S2 and TechniSat/Terratec subsystem IDs` and declares `vp1041_config` for use by the shared PCI ID table and DVB initialization path.

## Control Flow
At module load, `mantis_cards.c` includes this header and uses the ID constant/config pointer in `mantis_pci_table`. When a matching subsystem device probes, the selected `mantis_hwconfig` drives frontend init, GPIO power/reset, I2C mode, UART framing, and TS packet-size behavior.

## Dependencies
The header depends on `struct mantis_hwconfig` from common Mantis state and, for voltage helper declarations where present, DVB frontend voltage types.

## Integration Points
It connects the board-specific `.c` implementation to `mantis_cards.c` without exposing private demod/tuner setup details.

## Risks
Incorrect subsystem IDs prevent device binding or bind the wrong board config. Mismatched exported config declarations break linkage or runtime board setup.

## Test/Build Signals
Compile-time signal is successful inclusion by `mantis_cards.c`; runtime signal is matching PCI devices selecting the expected model config.
