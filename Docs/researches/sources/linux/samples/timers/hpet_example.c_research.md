# Research: sources/linux/samples/timers/hpet_example.c

## Purpose
Provide a user-space exerciser for the HPET character device.

## Important APIs/Data Structures
Defines a command table mapping `open-close`, `info`, `poll`, and `fasync` to handlers. Uses `struct hpet_info`, HPET ioctls `HPET_INFO`, `HPET_IRQFREQ`, `HPET_EPI`, `HPET_IE_ON`, `poll`, `read`, `fcntl(O_ASYNC)`, and `SIGIO`.

## Control Flow
Main dispatches by command. `open-close` tests opening the device. `info` prints HPET metadata. `poll` configures interrupt frequency, enables interrupts, polls for expirations, reads counts, and reports elapsed time. `fasync` installs a SIGIO handler, configures async notification, enables HPET interrupts, and waits for signals.

## Dependencies
Requires an HPET device node, HPET UAPI support, and permissions to open/configure it.

## Integration Points
Exercises HPET char-device ioctl, blocking poll/read behavior, and asynchronous signal notification.

## Risks
The `fcntl` error checks compare to `1` rather than `< 0`, which is suspicious. `atoi` inputs are not validated.

## Test/Build Signals
Builds as `hpet_example`; runtime signals are printed HPET info, poll expirations, or SIGIO counts.
