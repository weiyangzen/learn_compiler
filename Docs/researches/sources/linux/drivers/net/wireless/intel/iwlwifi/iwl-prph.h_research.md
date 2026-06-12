# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-prph.h

## Purpose
`iwl-prph.h` is the internal periphery register map for iwlwifi hardware. It defines PRPH address ranges, power-management registers, scheduler registers, firmware boot/status registers, FIFO debug registers, radio access registers, monitor/debug buffer registers, ownership/CSME registers, reset doorbells, and hardware identification bit extractors.

## Important APIs/Data Structures
- APMG and shared APMG constants cover clock, reset, power source, RF-kill, and wake controls.
- Scheduler constants define SCD queue context/status/translation regions and control registers.
- Firmware boot/debug constants include uCode load status, secure load header addresses, monitor buffer registers, current PC registers, and FSEQ version/id registers.
- Ownership and platform registers include WFPM, CNVI/CNVR IDs, AUX ownership bits, WiAMT presence bits, and doorbells.
- Bit-extraction macros decode CRF/CNVI IDs and WMAL/DPHY indirect access status.

## Control Flow
The file has no functions; it supplies constants used by PRPH read/write helpers and transport flows. Callers use `iwl_read_prph()`, `iwl_write_prph()`, or UMAC-offset helpers to access these addresses.

## Dependencies
It includes Linux bitfield helpers. It is consumed by I/O, PCIe transport, scheduler, NVM MAC-address reads, firmware boot/reset, debug dump, and power-management code.

## Integration Points
The register names bridge driver code and hardware/firmware documentation. `iwl-io.c` uses NMI and doorbell constants, NVM parsing reads WFMP MAC address registers, and scheduler helpers use SCD constants.

## Risks
This is hardware ABI data. Wrong offsets or masks can break power sequencing, reset, ownership arbitration with CSME, firmware load, or debug collection. Some constants are generation-specific, so callers must choose the correct family-specific path and apply UMAC offsets where required.

## Test/Build Signals
Build coverage comes from all PRPH consumers. Runtime signals include successful firmware boot, reset, RF-kill, CSME ownership handoff, and meaningful debug register dumps across supported hardware families.
