# Research: sources/linux/include/linux/mfd/idtRC38xxx_reg.h

## Purpose
This header defines register addresses and bit fields for Renesas/IDT RC38xxx/FC3 timing devices. It spans global reset, device identification, FODs, TDC/APLL, time-sync channels, low-pass filter control, DPLL/reference monitor state, and firmware-selected register variants.

## Important APIs/Data Structures
Key macros include global reset and device ID fields, FC3W versus FC3A address variants, TDC measurement and FIFO fields, TOD counter/load controls, LPF config fields, DPLL status/reference priority fields, firmware config addresses, and selector macros `IDTFC3_FW_REG` and `IDTFC3_FW_FIELD`. Enums define LPF modes, TDC mux choices, measurement modes, DPLL states, firmware versions, and reference frequencies. `struct idtfc3_hw_param` stores clock frequencies.

## Control Flow
Consumers choose register addresses based on detected firmware version, configure TDC and DPLL blocks, request TOD counter operations, and decode FIFO or status fields.

## Dependencies
The header requires bit macros such as `BIT()`, `GENMASK()`, and `GENMASK_ULL()` from users. It provides no IO implementation.

## Integration Points
DPLL/PTP/timing drivers use this header with their bus access layer. Firmware-version macros bridge one driver across FC3W and FC3A register layouts.

## Risks
Version selection is central; using a default register against FC3A can target the wrong block. Wide masks such as 52-bit sync counters require 64-bit handling.

## Test/Build Signals
Build signals include successful compilation of field macros and structs. Runtime signals include correct device ID classification, reference monitor status, TDC FIFO behavior, and firmware-specific address selection.
