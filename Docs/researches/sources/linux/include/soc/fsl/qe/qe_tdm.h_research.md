# Research: sources/linux/include/soc/fsl/qe/qe_tdm.h

## Purpose
Declares internal QUICC Engine TDM setup definitions for serial interface RAM entries, SI mode fields, TDM framing modes, and UCC fast integration.

## Important APIs/Data Structures
Macros define SI RAM entry bits (`SIR_LAST`, `SIR_BYTE`, count/channel selectors, shadow/global/MCC flags) and SI mode register fields (`SIMR_*`). Enums describe Tx/Rx timeslot direction, T1/E1 framer type, and normal/internal-loopback mode. Structures `si_mode_info`, `ucc_tdm_info`, and `ucc_tdm` describe SI programming, UCC fast parameters, SIRAM location, TDM port, framer mode, timeslot counts, and Tx/Rx masks. Functions are `ucc_of_parse_tdm()` and `ucc_tdm_init()`.

## Control Flow
A driver parses device-tree TDM data into `ucc_tdm` and `ucc_tdm_info`, then initializes SI mode registers and SIRAM entries for selected Tx/Rx timeslots. UCC fast parameters are embedded so the TDM setup can coordinate clocks, sync signals, and UCC behavior.

## Dependencies
Includes Linux list/types, QE memory map and common QE APIs, plus UCC and UCC fast headers. It depends on `struct device_node` for OF parsing and QE SI/UCC hardware.

## Integration Points
Used by QE TDM-capable protocol drivers such as QMC or serial telecom interfaces. It connects device-tree configuration, SI routing tables, UCC fast channels, and TDM frame layout.

## Risks
Timeslot masks and SIRAM entry IDs must match the selected TDM port and frame type; wrong masks can route data to the wrong channel. Internal loopback and clock/sync field programming can silently break external T1/E1 links. The SIRAM pointer is MMIO and must be accessed accordingly.

## Test/Build Signals
Build signals include QE TDM users compiling. Runtime signals include successful OF parse, expected SI mode register programming, correct Tx/Rx timeslot routing, and loopback or external framer data moving through the UCC.
