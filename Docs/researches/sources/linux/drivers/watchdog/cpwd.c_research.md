# Research: sources/linux/drivers/watchdog/cpwd.c

## Purpose
This file implements the Sun CP1400/CP1500 hardware watchdog interface. It exposes three watchdog misc devices corresponding to RIC, XIR, and POR timers and supports both Linux watchdog ioctls and Solaris-compatible ioctls.

## Important APIs/data structures
`struct cpwd` holds the mapped PLD/timer register area, lock, IRQ, Open Firmware option state, broken-PLD flag, and three per-device miscdevice records. Register helpers `cpwd_readw`, `cpwd_writew`, `cpwd_readb`, and `cpwd_writeb` handle little-endian timer access. The file operations are `cpwd_open`, `cpwd_ioctl`, `cpwd_write`, `cpwd_read`, and `cpwd_release`.

## Control flow
Probe maps the Open Firmware resource, reads `/options` watchdog settings, detects the defective CP1400 model, configures per-timer misc devices and default timeouts, and registers all three devices. Open validates the minor and lazily requests the shared IRQ. Linux ioctls support support/status, keepalive, and enable/disable options; Solaris ioctls support start, stop, and status. The interrupt stops WD0 and marks it serviced. Remove deregisters misc devices, stops timers when allowed, tears down the workaround timer, frees IRQ, and unmaps registers.

## Dependencies
The driver depends on SPARC/Open Firmware platform devices, miscdevice APIs, timers, IRQ handling, `asm/watchdog.h` Solaris ioctl definitions, MMIO, and user-copy helpers.

## Integration points
It binds to OF node name `watchdog` and uses fixed minors 212-214 rather than the watchdog core. The defective PLD workaround uses a global `timer_list` to continually reset stopped timers whose interrupts cannot be masked.

## Risks
The `cpwd_write` path uses `iminor(inode)` directly as an array index, while other paths subtract `WD0_MINOR`; that is a notable index-safety hazard if reached. Interrupt masking defects require periodic timer resets. Global singleton state prevents multiple devices.

## Test/build signals
Build coverage requires SPARC-related headers and `asm/watchdog.h`. Runtime validation should check all three minors, Linux and Solaris ioctl paths, first-open IRQ registration, broken model behavior, and cleanup after partial misc registration failure.
