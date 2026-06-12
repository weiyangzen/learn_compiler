# Research: sources/linux/drivers/usb/typec/ucsi/ucsi_stm32g0.c

## Purpose
This file implements an I2C UCSI driver for STMicroelectronics STM32G0 Type-C PD controllers. It also supports optional firmware loading through the STM32 I2C bootloader when a `firmware-name` property is supplied.

## Important APIs and Data Structures
`struct ucsi_stm32g0` tracks the normal I2C client, optional bootloader dummy client, bootloader state/version, firmware name, UCSI handle, suspend state, and wakeup flag. Bootloader helpers implement STM32 command, address, read, write, erase, and ACK handling. UCSI operations map version, CCI, message-in, and control accesses to I2C register reads/writes.

## Control Flow
Probe creates the UCSI object, probes whether the controller is running firmware or bootloader, registers IRQ-backed UCSI if firmware is active, and optionally requests firmware asynchronously. The firmware callback compares embedded firmware info with the running version, resets into bootloader if needed, mass-erases flash, writes the image in 256-byte chunks, updates option bytes to boot from main flash, waits for reboot, and registers UCSI. The IRQ handler reads CCI and calls `ucsi_notify_common()`. Suspend disables IRQ delivery until I2C resumes, preserving wakeup signaling.

## Dependencies
The file depends on I2C transfers, firmware loader, threaded IRQs, device properties, UCSI core, unaligned big-endian helpers, PM sleep helpers, and STM32 bootloader protocol constants.

## Integration Points
It binds to I2C ID `stm32g0-typec` and OF compatible `st,stm32g0-typec`. It integrates with UCSI core through `ucsi_stm32g0_ops`, with system firmware via `firmware-name`, and with power management via wake-capable IRQ handling.

## Risks
Firmware flashing is high-risk: failed erase/write/option-byte updates can leave the controller in bootloader mode. Bootloader ACK parsing, I2C address switching, and timing delays are device-specific. The IRQ path assumes CCI can be read immediately. Suspend/resume must avoid I2C access while the bus is suspended.

## Test and Build Signals
Build requires I2C, firmware loading, IRQ, PM sleep, and UCSI support. Runtime signals include reading UCSI version at normal address, optional bootloader version detection, successful IRQ request, UCSI registration, firmware callback logs for update/no-update, restored registration after flashing, and wake events reported after suspend.
