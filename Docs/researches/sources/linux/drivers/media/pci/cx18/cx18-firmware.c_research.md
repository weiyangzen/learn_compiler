# Research: sources/linux/drivers/media/pci/cx18/cx18-firmware.c

## Purpose
This file initializes CX23418 power, clocks, DDR memory, and CPU/APU firmware. It also halts firmware during removal and programs low-level memory/client registers required before capture firmware can run.

## Important APIs/Data Structures
Public functions are `cx18_firmware_init()`, `cx18_halt_firmware()`, `cx18_init_power()`, and `cx18_init_memory()`. Local loaders `load_cpu_fw_direct()` and `load_apu_fw_direct()` request `v4l-cx23418-cpu.fw` and `v4l-cx23418-apu.fw`. `struct cx18_apu_rom_seghdr` describes segmented APU ROM records.

## Control Flow
Power init programs PLLs, clock selects, half-clock selects, and clock enables. Memory init resets DDR, writes card-specific DDR timing from `cx->card->ddr`, enables bus timeout and client windows. Firmware init masks DSP interrupts, resets processors, enables mailbox IRQs, loads CPU firmware with paged MMIO verification, initializes SCB, loads segmented APU firmware, releases CPU reset, waits for APU reset exit, disables CPU ack IRQ generation, sends a benign mailbox peek command, and initializes GPIO-related register state. Halt asserts processor resets and ADEC control bits.

## Dependencies
It depends on firmware loading, `cx18-io.h`, `cx18-scb.h`, `cx18-irq.h`, `cx18-mailbox.h`, and card DDR data from `cx18-cards.h`.

## Integration Points
Probe calls power and memory init before subdevice setup and again after EEPROM card refinement. First open calls `cx18_firmware_init()` twice through `cx18_init_on_first_open()`. Mailbox and IRQ paths must be initialized before the firmware liveness command.

## Risks
Firmware and DDR programming are hardware-critical. Card table DDR errors, paged MMIO mistakes, missing firmware files, or processor reset timing failures prevent all capture. The double firmware initialization workaround in the driver depends on this routine being repeatable.

## Test/Build Signals
Build validates firmware and mailbox constants. Runtime logs should show CPU/APU firmware loaded and no liveness command failure. Failures include missing firmware, write verification mismatch, inability to stop/start CPU, or mailbox command errors.
