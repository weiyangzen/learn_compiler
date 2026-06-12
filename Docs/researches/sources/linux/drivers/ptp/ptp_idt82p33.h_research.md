# Research: sources/linux/drivers/ptp/ptp_idt82p33.h

## Purpose
`ptp_idt82p33.h` defines private constants, channel state, device state, and firmware-record layout for the Renesas/IDT 82P33xxx PTP driver.

## Important APIs/Data Structures
- Constants define the default firmware file, maximum PHC PLLs, trigger clocks, periodic outputs, TOD byte count, DCO limits, measurement counts, snap/DDCO thresholds, output mask addresses, default masks, write-phase limits, and phase resolution.
- `struct idt82p33_channel` embeds `ptp_clock_info`, registered PHC, parent pointer, PLL mode, delayed adjtime workaround work, current frequency, DDCO state, output mask, EXTTS trigger/status state, PLL number, and DPLL/TOD register offsets.
- `struct idt82p33` holds all channels, device/regmap/MFD pointers, PLL/EXTTS masks, single-shot flag, delayed EXTTS work, event-channel map, shared lock, and write-overhead measurement state.
- `struct idt82p33_fwrc` is the packed firmware record format.

## Control Flow
The header itself is declarative. `ptp_idt82p33.c` fills the device/channel structures during probe and uses the constants to bound firmware writes, phase adjustments, EXTTS polling, and output mask programming.

## Dependencies
It depends on Linux ktime, regmap, and IDT 82P33 MFD register definitions from `linux/mfd/idt82p33_reg.h`.

## Integration Points
This private header is consumed by `ptp_idt82p33.c` only. Build integration comes from `PTP_1588_CLOCK_IDT82P33` and the Makefile rule for `ptp_idt82p33.o`.

## Risks
Hardware limits are encoded as constants; changing them without matching datasheet/firmware behavior could permit invalid writes. The state includes delayed work and shared locks, so lifetime and cancellation must be correct in the C file.

## Test/Build Signals
Build signals include successful compilation against current MFD register enums and PTP types. Runtime confidence comes from channel initialization, mask programming, phase limit enforcement, and clean delayed-work teardown in the C driver.
