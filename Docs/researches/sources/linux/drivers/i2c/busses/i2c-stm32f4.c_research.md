# Research: sources/linux/drivers/i2c/busses/i2c-stm32f4.c

## Purpose
This file implements the STM32F4 I2C controller platform driver. It exposes a master-mode Linux I2C adapter using separate event and error IRQs, programs F4-specific CR/CCR/TRISE timing registers, and handles standard/fast mode read and write transfers through interrupt-driven state transitions.

## Important APIs and Data Structures
`struct stm32f4_i2c_dev` stores the adapter, device, MMIO base, completion, clock, selected speed, parent-rate, and active `struct stm32f4_i2c_msg`. `struct stm32f4_i2c_msg` stores the 8-bit target address, remaining count, buffer pointer, result, and STOP/repeated-start decision.

Important helpers compute peripheral clock frequency, rise time, speed mode/CCR, bus-free polling, byte read/write, transfer termination, receive address handling for 0/1/2/N byte reads, and event/error interrupt handling. The adapter algorithm is `stm32f4_i2c_algo`, advertising I2C and SMBus emulation.

## Control Flow
Probe maps registers, parses two IRQs from OF, enables the clock, resets the block, chooses standard or fast mode based on `clock-frequency`, requests event and error IRQs, configures timing/hardware, initializes the adapter, registers it, then disables the clock until transfers.

`stm32f4_i2c_xfer` enables the clock, transfers messages sequentially through `stm32f4_i2c_xfer_msg`, then disables the clock. A message enables event/error interrupts, waits for a free bus on the first message, emits START, and waits for completion. The event ISR handles START by writing the address, ADDR by clearing SR2 and configuring ACK/POS for reads, TXE/BTF by writing data or ending the transfer, and RXNE/BTF by reading data with the STM32F4-specific one-, two-, and three-byte receive sequences. The error ISR maps ARLO to `-EAGAIN`, ACK failure and bus error to `-EIO`, disables IRQs, and completes.

## Dependencies
The driver depends on OF platform devices, MMIO, two IRQ lines, a reset controller, a clock, Linux I2C core, completions, and `i2c-stm32.h` for common speed names. It matches `st,stm32f4-i2c`.

## Integration Points
The adapter registers with the I2C core using `i2c_add_adapter` and provides `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`. Device-tree `clock-frequency` selects standard or fast mode; reset control is mandatory. The file integrates with the generic platform driver/module framework.

## Risks
STM32F4 receive control is highly sequence-sensitive: ACK, POS, STOP/START, and SR2 clearing must occur in the correct order for 1-, 2-, and 3-byte reads. Probe uses `irq_of_parse_and_map` rather than managed platform IRQ getters, so IRQ mapping behavior depends on OF setup. Timeouts do not perform a full controller reset. Only standard and fast speeds are supported; fast-plus is not handled by this driver.

## Test and Build Signals
Build requires STM32 platform, reset, clock, and I2C support. Runtime validation should include 0-length, 1-byte, 2-byte, 3-byte, and longer reads; writes ending with STOP and repeated START; arbitration-lost and ACK-failure paths; bad parent clock frequency rejection; and clock/reset behavior around probe, transfer, and remove.
