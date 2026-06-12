# Research: sources/linux/drivers/char/ipmi/kcs_bmc_npcm7xx.c

## Purpose
Implements the Nuvoton NPCM7xx KCS BMC hardware driver. It binds a devicetree-described KCS channel to regmap-backed byte registers, IRQ setup, event masking, and broker registration.

## Important APIs/data structures
- `struct npcm7xx_kcs_reg`: per-channel register offsets for status, data out, data in, control, and interrupt enable.
- `struct npcm7xx_kcs_bmc`: wraps `struct kcs_bmc_device`, the syscon `regmap`, and a selected register-bank descriptor.
- Register ops: `npcm7xx_kcs_inb()`, `npcm7xx_kcs_outb()`, `npcm7xx_kcs_updateb()`.
- Channel/event controls: `npcm7xx_kcs_enable_channel()` and `npcm7xx_kcs_irq_mask_update()`.
- Platform hooks: `npcm7xx_kcs_probe()` and `npcm7xx_kcs_remove()`.

## Control flow
- Probe reads `kcs_chan` from devicetree, allocates state, gets the parent syscon regmap, maps the channel to the right register set, and populates `struct kcs_bmc_device`.
- It requests the downstream IRQ, disables OBE/IBF events initially, enables the channel, and registers the device with the KCS broker.
- Remove unregisters from the broker, disables the channel, and clears event masks.

## Dependencies
- Platform bus, OF properties, syscon/regmap, and IRQ helpers.
- Common KCS BMC device/broker interfaces.

## Integration points
- Supplies `kcs_bmc_device_ops` for the generic KCS broker.
- Higher-level KCS clients attach through `kcs_bmc_add_device()` once probe succeeds.

## Risks
- Probe trusts the DT `kcs_chan` property; invalid channel numbers abort early.
- All register access is byte-oriented as required by the hardware spec, so any wider access pattern in future changes would be incorrect.
- Unlike the Aspeed driver, there is no OBE emulation path; hardware IRQ support is assumed.

## Test/build signals
- Build signals are the OF match table, platform driver, and per-channel register table.
- Runtime signals include the probe log with channel and register offsets plus warnings on regmap failures.
