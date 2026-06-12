# Research: sources/linux/drivers/net/dsa/mt7530-mdio.c

## Purpose

This file is the MDIO-bus front end for the MediaTek MT7530/MT7531/MT7621 switch driver. It translates the switch register space into a regmap over MDIO pages, handles MDIO-specific reset/regulator setup, creates MT7531 SGMII PCS instances, and registers the shared MT753x DSA switch core.

## Important APIs/Data Structures

- `mt7530_regmap_write()` and `mt7530_regmap_read()` implement 32-bit switch register access over MDIO page register `0x1f`, low register slots, and high register `0x10`.
- `mt7530_regmap_bus` connects those read/write callbacks to `devm_regmap_init()`.
- `mt7531_create_sgmii()` creates per-port regmaps for MT7531 port 5/6 SGMII blocks and passes them to `mtk_pcs_lynxi_create()`.
- `mt7530_of_match` maps `mediatek,mt7621`, `mediatek,mt7530`, and `mediatek,mt7531` compatibles to entries in `mt753x_table`.
- `mt7530_probe()`, `mt7530_remove()`, and `mt7530_shutdown()` are the MDIO driver lifecycle hooks.
- `regmap_config` defines the 16-bit register, 32-bit value, 4-byte stride regmap used by the common driver.

## Control Flow

- Probe allocates `struct mt7530_priv`, records the MDIO bus/device, calls `mt7530_probe_common()` to allocate and initialize the shared DSA switch, and then performs MDIO-front-end setup.
- The `mediatek,mcm` property selects reset-control based MCM reset; otherwise an optional reset GPIO is requested for standalone switch reset.
- For `ID_MT7530`, the probe also obtains `core` and `io` regulators used later by the common setup path.
- A regmap is created over the MDIO register bus. For MT7531, `priv->create_sgmii` is set so common setup can create LynxI PCS instances after switch setup.
- `dsa_register_switch()` hands control to the DSA core, which will call the shared `.setup` operation in `mt7530.c`.
- Remove disables regulators, calls `mt7530_remove_common()`, and destroys any MT7531 LynxI PCS instances. Shutdown delegates to `dsa_switch_shutdown()`.

## Dependencies

- Depends on the shared declarations and `mt753x_table` in `mt7530.h` and implementation in `mt7530.c`.
- Uses Linux MDIO, OF, reset, regulator, GPIO descriptor, regmap, and module-driver infrastructure.
- Uses `pcs-mtk-lynxi` for MT7531 SGMII/802.3z/2500Base-X PCS support.
- DSA integration is through `dsa_register_switch()` after common switch allocation.

## Integration Points

- Device-tree compatibles choose the chip behavior table consumed by common code.
- The MDIO regmap is the common driver's register backend for all MT7530/MT7531 register operations.
- Reset and regulator resources requested here are acted on by common setup functions such as `mt7530_setup()` and `mt7531_setup()`.
- The optional SGMII creation callback integrates MT7531 SerDes ports with phylink through `priv->ports[5 + i].sgmii_pcs`.
- Remove/shutdown must coordinate with common DSA teardown and devm-managed resources.

## Risks

- Register access uses page and high/low register writes under the MDIO bus lock; incorrect locking or page calculation can corrupt accesses across concurrent PHY operations.
- `mt7530_regmap_read()` does not check negative return values from the low/high MDIO reads before composing `*val`, so bus errors after page selection may be hard to distinguish.
- Regulator disables in remove are called unconditionally; absent optional supplies or failed probe paths rely on regulator APIs tolerating the stored pointers.
- SGMII PCS creation starts at port 5 only when `priv->p5_sgmii` is true; incorrect strap detection in common setup can skip a needed PCS.
- The string `medatek,mcm` in the comment does not affect behavior, but the actual property read is `mediatek,mcm`; device-tree spelling must match code.

## Test/Build Signals

- Build signal: the module must link against the shared MT753x common object and LynxI PCS helpers when MT7531 support is enabled.
- Probe signal: an MDIO device with a matching compatible should create a regmap, allocate a DSA switch, and register without reset/regulator errors.
- Hardware signal: switch register reads via regmap should return stable chip IDs, and SGMII ports on MT7531 should expose phylink PCS state.
- Removal signal: unloading or unbinding should unregister DSA, disable supplies, and destroy PCS instances without leaked IRQs or delayed work from the common driver.
