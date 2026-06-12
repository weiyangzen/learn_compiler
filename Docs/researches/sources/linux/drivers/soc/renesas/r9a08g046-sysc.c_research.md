# Research: sources/linux/drivers/soc/renesas/r9a08g046-sysc.c

## Purpose
Provides RZ/G3L-specific system-controller data for the shared RZ SYSC driver, defining SoC identity and regmap access policy.

## Important APIs/Data Structures
- `rzg3l_sysc_soc_id_init_data` declares family `RZ/G3L`, expected ID `0x87d9447`, DEVID offset `0xa04`, and revision/specific-ID masks.
- `rzg3l_regmap_readable_reg()` permits XSPI, GETH, PCIe, I2C/I3C, power-ready, and clone-channel registers.
- `rzg3l_regmap_writeable_reg()` permits configuration/control writes while excluding monitor-only registers.
- `rzg3l_sysc_init_data` exports the callbacks and `max_register = 0xe2c`.

## Control Flow
The shared `rz-sysc.c` core consumes this data after matching `renesas,r9a08g046-sysc`. The callbacks are invoked by regmap access checks; this file itself has no platform driver or probe.

## Dependencies
Depends on `rz-sysc.h`, Linux bit helpers, and the RZ SYSC core.

## Integration Points
The data is referenced from the core match table under `CONFIG_SYSC_R9A08G046`. Syscon consumers use the resulting regmap for allowed system-controller registers.

## Risks
The access policy is a hard whitelist; omissions can break dependent devices, while over-permissive writes can alter system-level routing or power signals. The identity check depends on the product ID/mask matching actual silicon.

## Test/Build Signals
Build with `CONFIG_SYSC_R9A08G046`. Runtime signs include successful RZ/G3L soc-device registration and working syscon register access within the `0xe2c` limit.
