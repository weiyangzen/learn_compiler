# Research: sources/linux/include/uapi/linux/usb/tmc.h

## Purpose
This header exports the USB Test and Measurement Class userspace ioctl ABI and class request/status constants.

## Important APIs/Data Structures
Status constants describe success, pending, failure, and split/abort states. Request IDs cover abort, clear, capabilities, indicator pulse, and USBTMC-USB488 operations. Structures include `usbtmc_request`, `usbtmc_ctrlrequest`, `usbtmc_termchar`, and `usbtmc_message`. Ioctls cover clear/abort, timeout get/set, term character configuration, message read/write, async results, API version, USB488 capabilities and status byte operations, SRQ waits, auto-abort, cancel, and cleanup.

## Control Flow
Userspace opens a USBTMC device, configures timeout and term-char behavior, exchanges messages through read/write ioctls or regular I/O paths, and uses clear/abort/cancel operations for recovery. USB488 ioctls expose instrument-control operations such as REN, local lockout, trigger, and status byte reads.

## Dependencies
It depends on Linux fixed-width types and ioctl support.

## Integration Points
It integrates instrument-control applications with USBTMC and USB488-capable measurement devices.

## Risks
Long-running I/O and async behavior require careful timeout, cancel, and cleanup handling. Term-character and trailer flags affect message framing.

## Test/Build Signals
Build signals include ioctl and struct visibility. Runtime signals include capability queries, successful SCPI-style message exchange, timeout behavior, and recovery after abort/clear operations.
