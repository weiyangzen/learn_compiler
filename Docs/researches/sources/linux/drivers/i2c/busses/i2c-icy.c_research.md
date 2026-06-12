# Research: sources/linux/drivers/i2c/busses/i2c-icy.c

## Purpose

`i2c-icy.c` supports ICY Zorro cards, which expose a PCF8584-style I2C adapter on Amiga Zorro bus space. The driver deliberately uses polling through `i2c-algo-pcf`; IRQ support is documented as not implemented because the PCF8584/Zorro interrupt behavior can cause level-triggered interrupt storms.

## Important APIs and Data Structures

- `struct icy_i2c` stores the adapter, two register pointers (`reg_s0`, `reg_s1`), and an optional auto-created LTC2990 client.
- `struct i2c_algo_pcf_data` is allocated at probe and filled with PCF register callbacks.
- `icy_pcf_setpcf()` and `icy_pcf_getpcf()` read and write S0/S1 through Zorro byte accessors.
- `icy_pcf_getown()`, `icy_pcf_getclock()`, and `icy_pcf_waitforpin()` provide PCF algorithm configuration.
- `icy_ltc2990_node` supplies software-node properties for an onboard LTC2990 sensor.

## Control Flow

Probe allocates driver and algorithm state, sets up the adapter and PCF algorithm callbacks, reserves four bytes of Zorro address space, derives S0 and S1 virtual addresses, registers the PCF adapter through `i2c_pcf_add_bus()`, logs the controller address, and scans known addresses for an LTC2990 sensor. Removal unregisters the scanned sensor client and deletes the adapter.

The PCF algorithm handles all transfer sequencing by invoking the register callbacks and polling delay function. This file does not request or service an IRQ.

## Dependencies

Kconfig exposes `CONFIG_I2C_ICY`, dependent on `ZORRO`, and selects `I2C_ALGOPCF`. The source uses Zorro device IDs, Amiga/Zorro accessors, `i2c-algo-pcf`, software nodes, and normal I2C client creation APIs.

## Integration Points

It binds Zorro ID `ZORRO_ID(VMC, 15, 0)` under driver name `"i2c-icy"`. The adapter is named `"ICY I2C Zorro adapter"`. If an LTC2990 is present at one of `0x4c` through `0x4f`, the driver creates a client with measurement-mode properties so the `ltc2990` hwmon driver can bind.

## Risks

IRQ support is intentionally absent, so transfer latency depends on polling. Automatic LTC2990 scanning is board-specific and should not create false positives on incompatible hardware. The driver assumes the PCF8584 is placed at the beginning of the AutoConfig address space with S1 at base+2. Register access uses Zorro address translation and must not be converted to generic MMIO helpers without preserving bus semantics.

## Test and Build Signals

Build with `CONFIG_I2C_ICY` and Zorro support. Runtime signals include successful Zorro match, memory-region reservation, `i2c_pcf_add_bus()` success, basic I2C transfer through polling, and optional LTC2990 client creation. Negative checks include absent sensor handling, register reservation failure, and adapter add failure.
