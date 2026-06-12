# Research: sources/linux/include/linux/mfd/ingenic-tcu.h

## Purpose
This header defines the register layout for Ingenic JZ47xx Timer/Counter Unit hardware. It supports watchdog, timer enable/status/flag/mask control, PWM output, operating-system timer registers, and per-channel register addressing.

## Important APIs/Data Structures
The file exports register offset macros such as `TCU_REG_WDT_*`, `TCU_REG_TER`, `TCU_REG_TFR`, `TCU_REG_TMR`, `TCU_REG_TDFR0`, `TCU_REG_TCSR0`, and OST registers. Field macros cover parent clock selection, prescaler bits, PWM shutdown/initial-level/output enable, watchdog enable, channel stride, and channel register address helpers.

## Control Flow
There is no executable control flow. Consumers enable or disable timers through set/clear registers, configure channel count/half/full data registers, select clock and prescaler in TCSR, and handle flags or masks for timer interrupts.

## Dependencies
The header includes `<linux/bitops.h>` for `BIT()`. IO, clock, irqchip, PWM, and watchdog behavior is implemented by consuming drivers.

## Integration Points
Clocksource, clockevent, PWM, and watchdog drivers can share these register definitions while using their own subsystem APIs.

## Risks
The TCU uses set/clear shadow registers for several operations; writing the base register instead of set/clear variants can have different semantics. Channel stride helpers assume contiguous channel layout from channel zero.

## Test/Build Signals
Build signals include TCU timer/PWM/watchdog drivers compiling. Runtime signals include timer interrupts, PWM duty changes, watchdog enable behavior, and correct per-channel register offsets.
