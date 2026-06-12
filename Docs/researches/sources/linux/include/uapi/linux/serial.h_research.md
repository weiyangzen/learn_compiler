# Research: sources/linux/include/uapi/linux/serial.h

## Purpose
`serial.h` defines userspace-visible serial port configuration structures and constants used by tty serial ioctls. It covers legacy UART identification, multiport cards, line counters, RS-485 mode, and ISO7816 smart-card mode.

## Important APIs/Data Structures
`struct serial_struct` describes port type, line, I/O type, IRQ, flags, base baud, close delays, custom divisor, hub6, I/O addresses, and reserved fields. `struct serial_multiport_struct` describes multiport card IRQ/status masks. `struct serial_icounter_struct` reports modem and line error counters. `struct serial_rs485` carries RS-485 flags and delays, including address modes and RS-422 mode. `struct serial_iso7816` carries ISO7816 flags and timing parameters. Constants define classic 8250-compatible port types, serial I/O mapping types, UART config flags, close-wait sentinels, and RS-485/ISO7816 bit flags.

## Control Flow
Userspace obtains or sets serial configuration through tty ioctls, configures RS-485 or ISO7816 modes, and reads counters for diagnostics. The kernel serial core and low-level drivers validate requested modes and translate ABI structures into hardware configuration.

## Dependencies
The header depends on Linux constant/type definitions and `linux/tty_flags.h`.

## Integration Points
Integration points include tty serial drivers, `setserial`, industrial RS-485 applications, smart-card readers, modem control tools, and embedded board configuration.

## Risks
Many fields are legacy and driver-specific; unsupported flags may be ignored or rejected. I/O addresses and IRQ values are sensitive on old platforms. RS-485 delay/address fields require correct unit handling and driver capability filtering to avoid bus contention.

## Test/Build Signals
Signals include UAPI builds, tty ioctl round trips, RS-485 mode validation on capable hardware, ISO7816 configuration tests, serial counter increment tests, and compatibility checks for `setserial`.

