# Research: sources/linux/drivers/char/ipmi/kcs_bmc_aspeed.c

## Purpose
Implements the Aspeed LPC-backed KCS BMC hardware driver. It maps device-tree configuration into SoC register programming, IRQ setup, channel enablement, and event-mask handling for up to four KCS channels.

## Important APIs/data structures
- `struct aspeed_kcs_bmc`: wraps `struct kcs_bmc_device`, a syscon `regmap`, upstream SerIRQ config, and an OBE polling timer.
- Register access ops: `aspeed_kcs_inb()`, `aspeed_kcs_outb()`, `aspeed_kcs_updateb()`.
- Address/IRQ configuration helpers: `aspeed_kcs_set_address()`, `aspeed_kcs_config_upstream_irq()`, `aspeed_kcs_config_downstream_irq()`.
- Event mask and channel control: `aspeed_kcs_irq_mask_update()` and `aspeed_kcs_enable_channel()`.
- Platform entry points: `aspeed_kcs_probe()` and `aspeed_kcs_remove()`.

## Control flow
- Probe validates the parent LPC binding, infers the KCS channel from reg offsets, reads `aspeed,lpc-io-reg`, optionally reads upstream IRQ properties, allocates state, and gets the parent regmap.
- It programs host-visible I/O addresses, requests the host-to-BMC IRQ, optionally configures BMC-to-host SerIRQ, disables events initially, enables the channel, and registers the device with `kcs_bmc_add_device()`.
- Because Aspeed hardware lacks a native OBE interrupt, enabling OBE events may switch to a short polling timer that calls `kcs_bmc_handle_event()` once OBF clears.
- Remove unregisters the broker device, disables the channel and IRQ masks, marks the OBE timer dead, and synchronously deletes it.

## Dependencies
- Platform bus, OF properties, syscon/regmap, timer, IRQ, and polling helpers.
- The common KCS BMC broker/device interfaces.

## Integration points
- Supplies a `kcs_bmc_device_ops` implementation for the common KCS BMC layer.
- Connects devicetree-described Aspeed LPC hardware to higher-level consumers such as `kcs_bmc_cdev_ipmi` and `kcs_bmc_serio`.

## Risks
- Channel/address programming is hardware-generation-specific; wrong DT reg tuples or SerIRQ type/id values fail probe or misroute interrupts.
- OBE is emulated by polling, so response latency and race handling differ from IBF IRQ delivery.
- ODR writes may trigger upstream IRQ assertions, so accidental writes are externally visible.

## Test/build signals
- Build signals are the OF match table, platform driver, and explicit support for AST2400/2500/2600 LPC variants.
- Runtime signals include probe logs naming the channel and I/O base, plus warnings when regmap operations fail or unsupported IRQ configuration is requested.
