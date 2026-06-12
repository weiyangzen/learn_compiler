# Research: sources/linux/include/soc/at91/at91sam9_ddrsdr.h

## Purpose
Documents register offsets and bit definitions for the Atmel AT91 DDR/SDR SDRAM controller. It is used by low-level memory-controller, power-management, and platform code to program SDR, DDR, LPDDR, LPDDR2/3, and DDR2 modes on SAM9-class hardware.

## Important APIs/Data Structures
The header provides only macros. Important register groups include mode, refresh timer, configuration, timing parameter registers T0/T1/T2, low-power mode, memory device, DLL information, high-speed control, delay I/O registers, and write-protection status. Field macros cover command modes, row/column geometry, CAS latency, timing delays, low-power options, device type, data bus width, DLL control, and write-protect key/status bits.

## Control Flow
Initialization code writes geometry and timing fields, issues memory command sequences through `AT91_DDRSDRC_MR`, configures refresh through `RTR`, optionally adjusts DLL/delay registers, and later uses low-power fields for self-refresh or power-down transitions. Write protection can be enabled and violations inspected through WPMR/WPSR.

## Dependencies
No include dependencies are declared. Consumers must provide register access primitives, bit composition, and any required clock/timing calculations.

## Integration Points
Used by AT91/SAM9 board setup, suspend/resume, and memory initialization code that maps controller registers. It complements SFR and backup/power headers when DDR behavior is coupled to system low-power state.

## Risks
Memory-controller programming is timing-sensitive; wrong field values can corrupt RAM or prevent boot/resume. Several fields are marked SAM9-only or memory-type-specific, so reusing macros on the wrong SoC/device type is risky. Write-protect keys and masks must be applied exactly.

## Test/Build Signals
Build signals are successful AT91 memory and power-management builds. Runtime signals include successful SDRAM initialization, stable refresh under load, correct suspend/resume self-refresh transitions, and no WPSR write-protect violations during normal operation.
