# Research: sources/linux/include/uapi/linux/lirc.h

## Purpose
This header defines the Linux infrared remote control ABI for raw/mode2 pulse streams, decoded scancodes, supported protocol IDs, and LIRC ioctl feature/configuration commands.

## Important APIs/data structures
- Mode2 values encode event type in the high byte and duration/value in the low 24 bits; macros such as `LIRC_SPACE`, `LIRC_PULSE`, `LIRC_VALUE`, and `LIRC_IS_*` construct and decode them.
- Feature bits describe send and receive modes plus carrier, duty-cycle, timeout, wideband, and measurement capabilities.
- Ioctls include `LIRC_GET_FEATURES`, send/receive mode queries, timeout range queries, carrier/duty/transmitter setters, timeout report control, carrier measurement, wideband receiver, and current timeout retrieval.
- `struct lirc_scancode` carries timestamp, flags, protocol, keycode, and scancode for `LIRC_MODE_SCANCODE`.
- `enum rc_proto` assigns stable protocol IDs for RC5/RC6, JVC, Sony, NEC, Sanyo, MCE, Sharp, XMP, CEC, iMon, RC-MM, Xbox DVD, and unknown/other.

## Control flow
Userspace opens a LIRC device, queries feature bits, configures supported send or receive mode via ioctls, then reads or writes either packed mode2 events or `struct lirc_scancode` records depending on the selected mode. Optional ioctls adjust carrier frequency, duty cycle, timeouts, and receiver behavior.

## Dependencies
The header depends on `linux/types.h` and `linux/ioctl.h`.

## Integration points
It integrates with IR receiver/transmitter drivers, rc-core protocol decoders, media/input stacks, and legacy `lircd` userspace. Feature bits bridge driver capabilities to applications.

## Risks
The high-byte/low-24-bit packed event format must be preserved; values beyond `LIRC_VALUE_MASK` are truncated by construction macros. Some feature defines are intentionally zero for never-implemented behavior and should not be treated as available. Ioctl availability is feature-dependent, and receive protocol flags are meaningful only for protocols that support toggle/repeat.

## Test/build signals
Signals include UAPI compile tests, ioctl feature probing tests, mode2 encode/decode tests, scancode struct size/layout checks, and device-level IR transmit/receive tests across representative protocols.
