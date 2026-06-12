# Research: sources/linux/include/soc/at91/at91sam9_sdramc.h

## Purpose
Defines AT91SAM9 SDRAM Controller register offsets and bit fields for classic SDRAM devices. It supports low-level setup of mode commands, refresh, geometry, timing, low-power behavior, interrupts, and memory type.

## Important APIs/Data Structures
The macro set covers `AT91_SDRAMC_MR`, `TR`, `CR`, `LPR`, interrupt enable/disable/mask/status registers, and `MDR`. Field definitions describe command mode, refresh count, column/row/bank layout, CAS latency, bus width, timing delays, low-power modes and timeouts, refresh error status, and SDRAM vs low-power SDRAM selection.

## Control Flow
Platform code programs configuration and timing registers, drives initialization commands via the mode register, configures refresh, and may enable or inspect refresh-error interrupts. Low-power code uses LPR fields to enter self-refresh, power-down, or deep power-down behavior.

## Dependencies
No explicit includes. Callers must supply MMIO access, timing calculations, and SoC-specific base addresses.

## Integration Points
Integrated by AT91 board, boot, and suspend code for SoCs using the SDRAMC block. It is narrower than the DDRSDR header and targets SDRAM-specific controller layouts.

## Risks
Incorrect geometry or timing macros can make memory unreliable immediately. Interrupt/status handling is limited to register definitions, so callers must clear and mask errors correctly. Low-power mode selection can make RAM inaccessible if used with unsupported memory.

## Test/Build Signals
Build signals are successful AT91 SDRAMC users compiling. Runtime signals include booting from configured SDRAM, refresh-error status staying clear, memory stress stability, and correct recovery from low-power transitions.
