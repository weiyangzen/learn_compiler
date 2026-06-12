# Research: sources/linux/include/linux/mfd/idt82p33_reg.h

## Purpose
This header is the register map for Renesas/IDT 82P33xxx synchronization devices. It focuses on DPLL, TOD, output mux, soft reset, and operational state definitions used by timing/PTP-related drivers.

## Important APIs/Data Structures
`REG_ADDR(page, offset)` builds register addresses. DPLL1/DPLL2 constants identify TOD config/status/trigger, operating mode/status, holdover frequency, phase offset, sync edge, and input mode registers. Bit masks cover TOD sync, phase offset enable, output squelch, PLL mode, combo mode, operating status, trigger fields, and soft reset. Enums describe PLL modes, hardware TOD trigger selections, and DPLL states.

## Control Flow
There is no code flow. Consumers program DPLL modes, configure TOD read/write triggers, read state registers, and optionally reset the device through the soft reset register.

## Dependencies
The file uses `BIT()` but does not include `bitops.h`, so users must include an appropriate bit macro header first.

## Integration Points
Clock, PTP hardware clock, and synchronization drivers use these definitions for register IO through their own bus/regmap layer.

## Risks
Trigger selection values are asymmetric for read and write in some cases. The address macro uses 7-bit offsets, so page/offset math must match the datasheet. Multiple IDT timing headers define similarly named enums, so include combinations can collide.

## Test/Build Signals
Build signals are timing drivers compiling with the enum names and masks. Runtime signals include correct DPLL state decoding, TOD read/write trigger behavior, and soft reset completion.
