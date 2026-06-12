# Research: sources/linux/drivers/net/dsa/realtek/realtek-smi.c

## Purpose
This file implements the Realtek Simple Management Interface transport for DSA switches. SMI uses GPIO bit-banging on MDC/MDIO-like lines rather than standard MDIO, and this file adapts that transport to the common RTL83xx switch core.

## Important APIs/Data Structures
- Bit-bang primitives include `realtek_smi_start()`, `realtek_smi_stop()`, `realtek_smi_write_bits()`, and `realtek_smi_read_bits()`.
- Byte helpers implement ACK-aware write and two-byte read sequencing.
- `realtek_smi_read_reg()` and `realtek_smi_write_reg()` are the regmap transport operations.
- `realtek_smi_write_reg_noack()` handles reset-like writes where the chip may stop acknowledging.
- `realtek_smi_info` passes read/write callbacks to `rtl83xx_probe()`.
- `realtek_smi_probe()`, `realtek_smi_remove()`, and `realtek_smi_shutdown()` are exported lifecycle helpers.

## Control Flow
Register access takes `priv->lock` with IRQ save, emits the SMI start sequence, sends the variant-specific read or write command, transfers low and high address bytes, transfers low and high data bytes, emits stop, and releases the lock. Probe runs the common RTL83xx probe, obtains optional `mdc` and `mdio` GPIO descriptors, sets the no-ack write callback, and registers the DSA switch. Remove unregisters the switch and releases common state. Shutdown delegates to common RTL83xx shutdown.

## Dependencies
- Common Realtek state and variants from `realtek.h`; common probe/register helpers from `rtl83xx.h`.
- GPIO descriptor API, platform device API, regmap callback conventions, delays, spinlocks, OF, and module exports.
- Variant fields `cmd_read`, `cmd_write`, and `clk_delay` supplied by chip-specific variants.

## Integration Points
- Included in `realtek_dsa.o` when `CONFIG_NET_DSA_REALTEK_SMI` is enabled.
- Platform chip drivers can call the exported SMI probe/remove/shutdown helpers.
- The common RTL83xx core uses the regmap callbacks to run chip detection and DSA setup.
- Device tree GPIO properties named `mdc` and `mdio` provide the physical SMI lines.

## Risks
- Timing is controlled by `variant->clk_delay`; too little delay can produce unreliable GPIO-level communication.
- ACK polling has a fixed retry count and returns `-ETIMEDOUT` on missing ACKs.
- The protocol is not MDIO despite using similar signal names, so substituting MDIO helpers would be incorrect.
- GPIO direction changes are part of the protocol and must be preserved to avoid bus contention or stuck reads.

## Test/Build Signals
- Build signal: compiled only with `CONFIG_NET_DSA_REALTEK_SMI`.
- Probe signal: optional GPIO acquisition and `rtl83xx_register_switch()` should succeed for a valid platform device.
- Runtime signal: regmap chip detection should succeed over SMI, and ACK timeouts should be absent during normal operation.
- Hardware signal: reset/no-ack writes should not be reported as failures solely because the chip stops acknowledging after reset.
