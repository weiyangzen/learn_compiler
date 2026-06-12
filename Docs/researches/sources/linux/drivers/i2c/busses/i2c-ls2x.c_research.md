# Research: sources/linux/drivers/i2c/busses/i2c-ls2x.c

## Purpose

This platform driver supports Loongson-2K and Loongson LS7A I2C controllers in master mode. It implements a byte-at-a-time interrupt/completion transfer model and supports firmware-derived bus timing.

## Important APIs/Data Structures

`struct ls2x_i2c_priv` embeds the adapter, MMIO base, parsed `i2c_timings`, and a command completion. Register definitions cover prescaler bytes, control, transmit/receive data, command, and status. Command/status bits model START, STOP, READ, WRITE, ACK/IACK, NACK, busy, arbitration lost, transfer-in-progress, and interrupt flag.

The algorithm uses `.xfer = ls2x_i2c_xfer` and functionality returns I2C plus SMBus emulation. PM ops disable interrupts on suspend and reinitialize on resume.

## Control Flow

Probe allocates state, maps registers, gets IRQ, initializes adapter fields and timeout, initializes completion, calls `ls2x_i2c_init()`, requests a shared IRQ, and registers the adapter with device-managed I2C registration.

Initialization enters frequency-setting mode, parses firmware timing and ACPI bus speed, defaults to 33 kHz if unspecified, writes the low/high prescaler bytes with byte writes, then enables normal operation, master mode, and interrupts.

Transfers iterate messages. Each message sends START plus the 8-bit address, then either writes all bytes or reads all bytes. `ls2x_i2c_xfer_byte()` writes a command and waits for interrupt completion. Send operations inspect status for arbitration loss and NACK. The final message issues STOP and polls until the bus is no longer busy. Timeout or STOP failure triggers controller reinitialization.

## Dependencies

The driver depends on platform devices, OF/ACPI firmware timing helpers, I2C core timing helpers, IRQs, completions, MMIO byte access, polling helpers, and runtime/system PM helpers.

## Integration Points

OF compatibles are `"loongson,ls2k-i2c"` and `"loongson,ls7a-i2c"`; ACPI ID is `"LOON0004"`. The adapter uses `device_set_node()` so child devices can come from either firmware description path.

## Risks

The controller manual requires byte accesses because wider writes truncate high bits; future changes must preserve `writeb()` access. Transfer sequencing sends START for each message and only STOP after the final message. Timeout or STOP failure requires reinitialization to recover. Default 33 kHz bus speed is empirical and may surprise boards lacking firmware timing.

## Test/Build Signals

Build signals include successful OF and ACPI match table compilation. Runtime signals include adapter registration, shared IRQ handling with IF set, successful byte completions within the 100 ms adapter timeout, and no repeated `-ETIMEDOUT`, `-EAGAIN`, `-ENXIO`, or reinitialization paths under normal bus traffic.
