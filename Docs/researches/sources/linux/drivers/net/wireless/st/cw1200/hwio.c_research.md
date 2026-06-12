# Research: sources/linux/drivers/net/wireless/st/cw1200/hwio.c

## Purpose
This file implements low-level register, queue data, indirect AHB/APB, and IRQ-enable access for CW1200 hardware using the abstract `hwbus_ops`.

## Important APIs/data structures
Public functions are `cw1200_reg_read`, `cw1200_reg_write`, `cw1200_data_read`, `cw1200_data_write`, `cw1200_indirect_read`, `cw1200_apb_write`, and `__cw1200_irq_enable`. Internal helpers translate SPI-style register IDs to 17-bit SDIO-like bus addresses and perform 16/32-bit little-endian register accesses.

## Control flow
Register read/write wrappers take the bus lock, call internal bus memcpy helpers, and release the lock. Data read/write use `ST90TDS_IN_OUT_QUEUE_REG_ID`, rotate RX/TX buffer IDs, and retry up to three times. Indirect reads write the target address, set a prefetch bit, poll for it to clear, then read the data port. APB writes set the base address and write the SRAM data port. IRQ enable updates either config-register IRQ bits or control bits depending on hardware type.

## Dependencies
It depends on `struct cw1200_common`, `hwio.h` register constants, and `hwbus_ops` callbacks supplied by SDIO or SPI.

## Integration points
Firmware loading, BH RX/TX, wake/sleep control, and hardware detection all flow through these functions. `__cw1200_irq_enable` is called by bus IRQ handlers, firmware setup, BH teardown, and core release under the bus lock.

## Risks
Buffer alignment is checked for large reads. Address length limits prevent more than `0xfff` words per indirect access. Retry loops log errors but return the final transport status. IRQ-enable register width differs by hardware type; using the wrong type before detection would misprogram registers.

## Test/build signals
Runtime signals are readable config/control registers, successful firmware APB/AHB transactions, stable queue data transfers, no repeated retry logs, and correct interrupt gating.
