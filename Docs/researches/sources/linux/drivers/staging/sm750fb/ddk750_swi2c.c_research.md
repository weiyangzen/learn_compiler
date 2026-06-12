# Research: sources/linux/drivers/staging/sm750fb/ddk750_swi2c.c

## Purpose
`ddk750_swi2c.c` implements a software I2C master for SM750/SM750LE using GPIO lines. It is used by SM750 hardware initialization to communicate with external display support chips, especially the CH7301 DVI chip on SM750LE boards.

## Important APIs/Data Structures
The exported APIs are `sm750_sw_i2c_init()`, `sm750_sw_i2c_read_reg()`, and `sm750_sw_i2c_write_reg()`. Internal helpers include `sw_i2c_scl()`, `sw_i2c_sda()`, `sw_i2c_read_sda()`, `sw_i2c_start()`, `sw_i2c_stop()`, `sw_i2c_write_byte()`, and `sw_i2c_read_byte()`. Static globals hold the selected clock/data GPIO numbers and register offsets for mux, data, and direction registers.

## Control Flow
Initialization validates GPIO numbers, selects normal SM750 or SM750LE register addresses, configures GPIO mux/power where available, and emits repeated stop cycles to release the bus. Write transactions issue start, address, register index, data byte, and stop, with each byte waiting for an ACK by sampling SDA. Read transactions issue start, write-address plus register index, repeated start, read-address, byte read, and stop.

## Dependencies
The file depends on `ddk750_chip.h`, `ddk750_reg.h`, `ddk750_swi2c.h`, and `ddk750_power.h`. It uses `peek32()`/`poke32()` MMIO helpers, `sm750_get_chip_type()`, and `sm750_enable_gpio()`.

## Integration Points
`sm750_hw.c` calls `sm750_sw_i2c_init(0, 1)`, reads CH7301 register `0x4a`, and writes CH7301 configuration values during SM750LE setup. The header `ddk750_swi2c.h` exposes the public entry points to the rest of the driver.

## Risks
The implementation uses global GPIO state, so it is not safe for multiple independent I2C buses. The wait loop is a calibrated busy loop rather than a kernel delay primitive. `sw_i2c_read_sda()` contains a suspicious direction-mask comparison using `!= ~dir_mask`, which can force direction changes in unexpected cases. ACK failure is surfaced for writes but read setup ignores return values from address/register writes.

## Test/Build Signals
Build validation is normal compilation of the SM750 framebuffer module. Runtime signals include successful SM750LE DVI initialization, correct CH7301 ID readback, clean I2C write return values, and visible display output after mode setup. Failure often appears as DVI no-signal, timeout-like I2C behavior, or write transactions returning `-1`.
