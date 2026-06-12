# Research: sources/linux/drivers/media/dvb-frontends/mn88472_priv.h

## Purpose
This private header centralizes MN88472 implementation state, firmware naming, and internal includes for the Panasonic MN88472 driver.

## Important APIs/data structures
- `MN88472_FIRMWARE` names the required firmware file `dvb-demod-mn88472-02.fw`.
- `struct mn88472_dev` contains three I2C clients, three regmaps, the DVB frontend, maximum I2C write length, crystal clock, and bitfields for active state, TS mode, and TS clock mode.

## Control flow
There is no executable control flow. `mn88472.c` allocates this structure at probe, stores it as I2C client data, uses it in all frontend callbacks, and frees it on remove.

## Dependencies
It includes `<media/dvb_frontend.h>`, `<linux/int_log.h>`, `mn88472.h`, `<linux/firmware.h>`, and `<linux/regmap.h>`. These cover DVB state, CNR math, public config, firmware loading, and register map access.

## Integration points
The private state links the public platform config to the three-bank regmap implementation. The firmware macro is consumed by `request_firmware()` and `MODULE_FIRMWARE()`.

## Risks
The bitfield `active` is the gate used by tuning/status functions; inconsistent updates can make operations return `-EAGAIN` or access a powered-down chip. `i2c_write_max` is used for firmware chunking and must remain greater than one. Client/regmap array indexes are bank contracts and must stay aligned with the implementation's register accesses.

## Test/build signals
Build signals are successful compilation of `mn88472.c` with this private state. Runtime signals include all three regmaps initialized, firmware found by the declared name, and active/TS fields driving init and tune behavior correctly.
