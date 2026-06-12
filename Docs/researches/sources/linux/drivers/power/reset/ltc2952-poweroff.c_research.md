# Research: sources/linux/drivers/power/reset/ltc2952-poweroff.c

## Purpose
Implements support for the LTC2952 PowerPath controller, including poweroff GPIO sequencing, watchdog-enable timing, kill output control, and panic notification behavior.

## Important APIs/Data Structures
`struct ltc2952_poweroff` stores GPIO descriptors, trigger timing, kernel-poweroff state, and notifier data. Key functions include `ltc2952_poweroff_start_wde`, IRQ handler `ltc2952_poweroff_handler`, `ltc2952_poweroff_kill`, `ltc2952_poweroff_default`, `ltc2952_poweroff_init`, `ltc2952_poweroff_notify_panic`, `ltc2952_poweroff_probe`, and remove.

## Control Flow
Probe reads GPIOs and timing properties, configures interrupts, initializes the controller, and installs poweroff/panic handling. Runtime IRQs track the LTC2952 power button or watchdog events. On kernel poweroff, the driver drives the kill signal or runs the default poweroff sequence.

## Dependencies
Depends on GPIO consumers, interrupts, ktime/delay helpers, panic notifier APIs, module/platform driver support, and reboot/poweroff infrastructure.

## Integration Points
Selected by `POWER_RESET_LTC2952`; it integrates external power-controller hardware with Linux shutdown and panic paths.

## Risks
Timing is central: watchdog-enable, trigger, and kill delays must match hardware strapping. Panic notifier behavior must avoid sleeping in inappropriate contexts. GPIO polarity errors can cut power unexpectedly or fail to power off.

## Test/Build Signals
Build with OF and GPIO/IRQ support. Tests should exercise button IRQs, configured timing windows, panic notifier registration, kill GPIO transitions, and actual power removal on LTC2952-equipped boards.
