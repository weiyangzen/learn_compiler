# Research: sources/linux/include/soc/at91/sama7-ddr.h

## Purpose
Defines SAMA7 UDDRC and DDR3 PHY register offsets and bits used for DDR initialization, self-refresh, port control, and PHY power/DLL/ZQ handling.

## Important APIs/Data Structures
The macro set is split between DDR3 PHY registers (`PIR`, `PGCR`, `PGSR`, `ACDLLCR`, `ACIOCR`, `DXCCR`, `DSGCR`, `ZQ0SR0`, `DXnDLLCR`) and UDDRC registers (`STAT`, `PWRCTL`, `DFIMISC`, `SWCTRL`, `SWSTAT`, `PSTAT`, and port-control offsets). Fields cover initialization trigger/done, DLL reset/lock/bypass/disable, clock and driver power-down, impedance status offsets, operating mode and self-refresh type, software self-refresh, DFI init complete, quasi-dynamic programming handshake, outstanding port transactions, and per-port control.

## Control Flow
DDR code sequences PHY initialization, waits for PHY done status, enables DFI completion, coordinates UDDRC software programming through SWCTRL/SWSTAT, checks operating/self-refresh state, drains ports via PSTAT, and toggles port controls or power-down bits during suspend/resume or reconfiguration.

## Dependencies
No explicit includes. Consumers provide MMIO access, polling/timeouts, and SoC power/clock sequencing.

## Integration Points
Used by SAMA7 memory-controller and low-power code that must coordinate UDDRC and DDR3 PHY state with SFRBU backup/power controls and system suspend/resume.

## Risks
DDR PHY/controller sequencing is fragile; skipping done/ack polling or touching quasi-dynamic registers outside the documented handshake can corrupt memory. Port outstanding-transaction masks must be honored before self-refresh or power changes. A macro name typo-like spelling (`ZQ0SRO`) should be treated carefully by users.

## Test/Build Signals
Build signals are SAMA7 DDR/power-management code compiling. Runtime signals include successful DDR initialization, clean self-refresh entry/exit, no outstanding transactions before port shutdown, and stable memory after suspend/resume.
