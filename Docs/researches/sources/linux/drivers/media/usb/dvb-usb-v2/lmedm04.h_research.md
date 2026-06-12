# Research: sources/linux/drivers/media/usb/dvb-usb-v2/lmedm04.h

## Purpose
This header supplies the command byte templates and STV0288 initialization table used by the LME2510/LME2510C DM04/QQBOX DVB-S USB driver.

## Important APIs/Data Structures
There are no exported functions. The important definitions are USB command macros for stream and PID control (`LME_ST_ON_W`, `LME_CLEAR_PID`, `LME_ZERO_PID`, `LME_ALL_PIDS`) and LNB voltage/power control (`LME_VOLTAGE_L`, `LME_VOLTAGE_H`, `LNB_ON`, `LNB_OFF`). `s7395_inittab[]` is a static register/value table terminated by `0xff, 0xff` for the STV0288 frontend used by Sharp BS2F7HZ7395 hardware.

## Control Flow
This file has no runtime control flow by itself. The macros are expanded into local command buffers in `lmedm04.c`, then passed through `lme2510_usb_talk()`. `s7395_inittab[]` is referenced by the STV0288 configuration used during frontend attach.

## Dependencies
It is included by `lmedm04.c` and assumes Linux integer typedefs such as `u8` are already available through included kernel headers. The initialization table is meaningful only to the `stv0288` frontend driver.

## Integration Points
The stream/PID macros integrate with the LME2510 device firmware protocol. The voltage macros integrate with DVB SEC voltage handling. The STV0288 table integrates with `struct stv0288_config` in `lmedm04.c`.

## Risks
The macros expand to brace-enclosed byte lists, so they are intended for array initialization rather than expression use. The initialization table is static in a header, which is acceptable for this single includer but would duplicate storage if included elsewhere. Command bytes are protocol constants without local validation, so mistakes affect hardware state directly.

## Test/Build Signals
Successful build requires this header to remain consistent with `lmedm04.c` expectations. Runtime signals are indirect: PID filter commands, LNB voltage changes, stream restart behavior, and STV0288 frontend initialization on Sharp S7395 devices.
