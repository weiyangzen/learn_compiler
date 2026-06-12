# Research: sources/linux/drivers/media/dvb-frontends/m88ds3103_priv.h

## Purpose
This private header defines internal state, chip IDs/types, firmware names, and large initialization register tables for the M88DS3103 family driver.

## Important APIs and Data Structures
Firmware macros name blobs for M88DS3103, M88DS3103B, M88DS3103C, and M88RS6000. Chip ID/type macros distinguish supported silicon. `struct m88ds3103_dev` stores all runtime driver state: I2C clients, regmap, config, frontend, status, firmware warm flag, mux, chip identity, clocks, DVB counters, and internal tuner address. `struct m88ds3103_reg_val` represents register/value table entries.

Static tables provide initialization sequences for M88DS3103 DVB-S, M88DS3103 DVB-S2, M88RS6000 DVB-S, M88RS6000 DVB-S2, and M88DS3103C DVB-S/S2-style setup.

## Control Flow
There is no standalone executable flow. `m88ds3103.c` selects these tables in `set_frontend()` based on chip ID and delivery system, then writes them with the table helper when the delivery system changes.

## Dependencies
The header includes DVB frontend, public `m88ds3103.h`, integer log, firmware, I2C mux, regmap, and math helpers needed by the main driver.

## Integration Points
This is the internal integration layer between chip detection, firmware selection, and per-delivery register programming. Public board code should use `m88ds3103.h`.

## Risks
The register tables are opaque hardware programming sequences. Any table corruption can break lock, TS output, or firmware behavior in ways that are hard to test without hardware. The private state combines several chip variants, so conditionals in the `.c` file must keep fields coherent.

## Test and Build Signals
Compile-time signals are table names and struct fields referenced by `m88ds3103.c`. Runtime signals are successful firmware warm-up, delivery-system transitions, lock acquisition, and stable stats after table programming.
