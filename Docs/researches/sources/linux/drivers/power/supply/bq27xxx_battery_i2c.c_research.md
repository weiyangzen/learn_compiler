# Research: sources/linux/drivers/power/supply/bq27xxx_battery_i2c.c

## Purpose
This file is the I2C transport wrapper for the BQ27xxx battery gauge family. It implements byte, word, and block register access over I2C, maps I2C/OF device ids to BQ27xxx chip ids, allocates per-device names, wires interrupts to the shared update path, and delegates battery behavior to the common BQ27xxx core.

## Important APIs/Data Structures
The file uses a global `DEFINE_IDA(battery_id)` to create unique names. Important functions are `bq27xxx_battery_i2c_read()`, `bq27xxx_battery_i2c_write()`, `bq27xxx_battery_i2c_bulk_read()`, `bq27xxx_battery_i2c_bulk_write()`, `bq27xxx_battery_i2c_probe()`, `bq27xxx_battery_i2c_remove()`, and the threaded IRQ handler.

The probe path fills `struct bq27xxx_device_info` with `dev`, chip id from `i2c_device_id.driver_data`, generated name, and all four bus callbacks. The I2C id table enumerates many supported BQ27xxx variants, and the OF table exposes corresponding `ti,*` compatible strings.

## Control Flow
Probe allocates a unique numeric id and cleanup action, builds a name like `<chip>-<id>`, allocates device info, assigns I2C callbacks, calls `bq27xxx_battery_setup()`, schedules an initial poll around one minute later, stores client data, and requests a threaded IRQ when one is provided. The IRQ handler calls `bq27xxx_battery_update()` directly.

Reads perform a two-message I2C transaction: write the register address, then read one or two bytes, retrying up to three times on `-EBUSY`. Word reads return little-endian 16-bit values. Writes send register plus one byte or little-endian word. Bulk reads use SMBus block read, while bulk writes send a register-prefixed buffer. Remove frees the IRQ if present and calls shared teardown.

## Dependencies
The wrapper depends on the I2C core, unaligned little-endian helpers, IRQ APIs, IDA allocation, delay helpers for retry, and exported BQ27xxx common-core functions and PM ops.

## Integration Points
This is the main bus glue for `bq27xxx_battery.c`. It supplies transport callbacks used by common register and data-memory code, adopts common PM operations through `bq27xxx_battery_battery_pm_ops`, and exposes chip selection through I2C ids and OF compatibles.

## Risks
OF entries do not carry `.data`; chip selection relies on the resolved I2C id, so modalias matching must map compatibles to the correct id table entry. IRQ allocation uses non-devm `request_threaded_irq()` and must be paired with remove-time `free_irq()`. Bulk write uses a fixed 33-byte buffer, matching the common 32-byte data-memory block plus register prefix; larger callers would overflow if introduced. I2C transfers that return a positive short count are treated inconsistently between read and write paths: writes check exact count, while reads convert data when `ret >= 0`.

## Test/Build Signals
Build signals are successful compilation with I2C, IRQ, and the BQ27xxx core. Runtime signals include unique power-supply names, successful initial setup and delayed poll scheduling, correct little-endian register values, successful block data-memory access on writable gauges, IRQ-triggered updates, clean remove freeing IRQ and canceling common work, and matching all listed I2C/OF device names to expected chip behavior.
