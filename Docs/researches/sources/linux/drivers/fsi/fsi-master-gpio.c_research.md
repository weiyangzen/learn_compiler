# Research: sources/linux/drivers/fsi/fsi-master-gpio.c

## Purpose
This platform driver implements a one-link FSI master by bit-banging the FSI protocol on GPIO lines. It is useful on systems without a hardware FSI controller or when direct GPIO control is required.

## Important APIs/Data Structures
`struct fsi_master_gpio` embeds `struct fsi_master` and stores clock/data/translator/enable/mux GPIOs, external mode, delay policy, last address cache, and send/echo delays. `struct fsi_gpio_msg` carries encoded protocol bits. Helper functions build absolute, relative, same-address, D_POLL, E_POLL, and TERM commands with CRC.

## Control Flow
Probe acquires required clock/data GPIOs plus optional trans/enable/mux, initializes pins and clocks, creates `external_mode` sysfs, and registers the FSI master. Read/write callbacks build an AR command under `cmd_lock`, send it with interrupts locally disabled during bit transitions, poll/read response tags and data, handle busy states with D_POLL, handle CRC response errors with E_POLL, and update the cached last address. Break sends the FSI break waveform and clears the address cache.

## Dependencies
The driver depends on GPIO consumer APIs, CRC4, local IRQ save/restore for timing-sensitive bit-banging, OF platform matching, trace events, and the FSI master ABI.

## Integration Points
It binds to `fsi-master-gpio` and registers a software-clocked FSI master with one link. `fsi-core.c` puts slaves into async mode when `FSI_MASTER_FLAG_SWCLOCK` is set. The external mode sysfs path lets another physical master own the bus.

## Risks
Protocol timing is sensitive to GPIO latency and interrupt masking. Optional GPIOs are used as if valid after probe, so board descriptions must provide the signals required by the active wiring. External mode returns `-EBUSY` for operations and triggers topology rescan.

## Test/Build Signals
Runtime signals include successful GPIO acquisition, external-mode file creation, master registration, FSI break success, CFAM scan success, and trace events showing command/response traffic without excessive CRC retries.
