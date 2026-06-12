# Research: sources/linux/drivers/i2c/busses/i2c-xgene-slimpro.c

## Purpose
This file implements the AppliedMicro X-Gene SLIMpro I2C/SMBus adapter. Instead of driving an I2C controller directly, it sends encoded commands to SLIMpro firmware through mailbox or ACPI PCC channels.

## Important APIs and Data Structures
`struct slimpro_i2c_dev` contains the adapter, mailbox/PCC channel handles, mailbox client, completion, DMA buffer for block transfers, and response pointer. Message encoding macros pack bus, chip, read/write, protocol, command length, and data length into three 32-bit words. `xgene_slimpro_i2c_algorithm` exposes only `.smbus_xfer`.

## Control Flow
Probe allocates context, configures the mailbox client, selects OF mailbox or ACPI PCC path, sets a DMA mask, initializes the SMBus adapter, and registers it. `xgene_slimpro_i2c_xfer()` dispatches each SMBus transaction type to byte/word/block helpers. Simple transfers send encoded messages and wait for response; block transfers DMA-map `ctx->dma_buffer` and pass its address to firmware. PCC mode prepares shared memory before `mbox_send_message()` and marks TX done after completion.

## Dependencies
The driver depends on mailbox APIs, optional ACPI PCC, DMA mapping, platform devices, OF/ACPI matching, and the SMBus side of the I2C core.

## Integration Points
It binds to OF compatible `apm,xgene-slimpro-i2c` and ACPI IDs `APMC0D40` and `APMC0D8B`. The adapter is named `MAILBOX I2C`, marked `I2C_CLASS_HWMON`, and uses the platform device's OF/ACPI node.

## Risks
The adapter supports SMBus transactions only, not generic `master_xfer`. Firmware response `0xffffffff` is treated as no device. Block reads copy from the DMA buffer even if the firmware operation returns an error. PCC operation requires IRQ-backed txdone support.

## Test and Build Signals
Build requires mailbox, DMA mapping, I2C, and optional ACPI PCC. Runtime tests should cover all supported SMBus sizes, OF mailbox and ACPI PCC paths, block DMA mapping failure, mailbox timeout, invalid response values, and channel cleanup on remove.
