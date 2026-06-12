# Research: sources/linux/drivers/net/dsa/mt7530-mmio.c

## Purpose

This file is the platform/MMIO front end for MT753x-family switches integrated into SoCs such as MT7988 and Airoha EN7581/AN7583. It allocates shared MT753x driver state, maps the switch register resource as an MMIO regmap, obtains reset control, and registers the common DSA switch.

## Important APIs/Data Structures

- `mt7988_of_match` maps `airoha,an7583-switch`, `airoha,en7581-switch`, and `mediatek,mt7988-switch` to `mt753x_table` entries.
- `sw_regmap_config` defines the MMIO register layout: 16-bit register addresses, 32-bit values, 4-byte stride, and maximum register `MT7530_CREV`.
- `mt7988_probe()` performs all platform resource acquisition and DSA registration.
- `mt7988_remove()` and `mt7988_shutdown()` coordinate common removal and DSA shutdown.
- `mt7988_platform_driver` binds the probe/remove/shutdown hooks to the platform bus as `mt7530-mmio`.

## Control Flow

- Probe allocates `struct mt7530_priv`, sets `priv->bus = NULL` to indicate non-MDIO register access, and calls `mt7530_probe_common()`.
- It obtains an unnamed reset control, maps platform resource 0 with `devm_platform_ioremap_resource()`, and initializes `priv->regmap` with `devm_regmap_init_mmio()`.
- After resources are ready, `dsa_register_switch()` registers the common DSA switch. The shared `.setup` path will use the MMIO regmap and the selected chip info.
- Remove fetches `priv` from platform driver data and calls `mt7530_remove_common()` when present.
- Shutdown calls `dsa_switch_shutdown()` and clears the platform driver data.

## Dependencies

- Depends on `mt7530.h` and the shared implementation in `mt7530.c`, especially `mt7530_probe_common()`, `mt7530_remove_common()`, and `mt753x_table`.
- Uses platform-device, OF match, reset-controller, regmap-MMIO, DSA, and managed resource APIs.
- Does not use an MDIO bus for top-level register access, but the common driver may still create an internal MDIO bus for switch PHYs.

## Integration Points

- Device-tree compatible data selects whether common setup behaves as MT7988, EN7581, or AN7583.
- The MMIO regmap is the shared driver's backend for reset, port, VLAN, FDB, phylink, and statistics register operations.
- Reset control acquired here is used by common setup, especially `mt7988_setup()`.
- DSA core integration is identical to the MDIO front end after registration; the difference is only transport and supported SoC-integrated variants.

## Risks

- `devm_platform_ioremap_resource()` errors are collapsed to `-ENXIO` instead of preserving the original error pointer value, which can reduce diagnostic detail.
- `priv->bus = NULL` is significant: common locking helpers skip MDIO bus locking on MMIO devices. Any common path that assumes `priv->bus` exists would break MMIO variants.
- The driver requires a reset control. Device trees without one fail probe even if hardware is already out of reset.
- The max register in `sw_regmap_config` must remain large enough for all integrated variants; new registers beyond `MT7530_CREV` would need config updates.

## Test/Build Signals

- Build signal: the platform module should link with the common MT753x code and compile with regmap-MMIO/reset APIs.
- Probe signal: a matching platform node should obtain reset, map one resource, initialize regmap, and register a DSA switch named through the common operations.
- Runtime signal: reset and switch setup should succeed without MDIO top-level bus access, and internal PHY management should still work through the common-created user MDIO bus.
- Variant signal: AN7583-specific setup should apply its connection-configuration tweak through common code when the compatible selects `ID_AN7583`.
