# Research: sources/linux/samples/pfsm/pfsm-wakeup.c

## Purpose

Userspace PFSM example that arms multiple TI TPS6594 PMIC finite-state machines for retention and wakes via an RTC alarm.

## Important APIs and Data Structures

Uses RTC ioctls `RTC_RD_TIME`, `RTC_ALM_SET`, `RTC_AIE_ON`, `RTC_AIE_OFF`, PFSM ioctls `PMIC_SET_RETENTION_STATE` and `PMIC_SET_ACTIVE_STATE`, and `struct pmic_state_opt`.

## Control Flow

The program opens one RTC and three PFSM device nodes, reads current RTC time, sets an alarm 30 seconds ahead with basic rollover handling, enables alarm interrupts, configures PMIC C/B/A into retention in reverse order with DDR retention set, blocks reading the RTC alarm, then disables interrupts and returns PMIC A to active.

## Dependencies

Depends on `/dev/rtc0`, platform-specific `/dev/pfsm-*` nodes, TPS6594 PFSM UAPI headers, and RTC alarm interrupt support.

## Integration Points

Built as `pfsm-wakeup`; targeted at TI j721s2-style platforms with three PMICs where PMIC_A is master.

## Risks

Device paths and PMIC count/order are hard-coded; time rollover does not adjust day/month; failed opens use zero-initialized fds and cleanup checks `if (fd)` which treats fd 0 specially; retention state can affect system power state.

## Test and Build Signals

Build with installed headers. Runtime signals are current time print, successful retention ioctl calls, alarm wake message, and PMIC active reset on exit path.
