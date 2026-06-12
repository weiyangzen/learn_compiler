# Research: sources/linux/drivers/net/dsa/xrs700x/xrs700x_mdio.c

## Purpose
This file is the MDIO transport frontend for the Arrow SpeedChips XRS700x DSA switch driver. It adapts the switch core's register map to the chip's indirect MDIO access registers and registers an `mdio_driver` that binds device-tree compatible XRS700x variants to the shared XRS700x switch implementation.

## Important APIs/Data Structures
- `xrs700x_mdio_reg_read()` and `xrs700x_mdio_reg_write()` implement custom `regmap` bus callbacks over an `mdio_device`.
- `xrs700x_mdio_regmap_config` describes 32-bit register addresses, 16-bit values, 2-byte register stride, big-endian formatting, no cache, and a maximum register through the final VLAN table entry.
- `xrs700x_mdio_probe()`, `xrs700x_mdio_remove()`, and `xrs700x_mdio_shutdown()` are the MDIO lifecycle hooks.
- `xrs700x_mdio_dt_ids` maps `arrow,xrs7003e`, `arrow,xrs7003f`, `arrow,xrs7004e`, and `arrow,xrs7004f` to switch info objects declared by the shared XRS700x driver.

## Control Flow
Probe allocates common switch state with `xrs700x_switch_alloc()`, creates a managed regmap using the MDIO callbacks, stores the private state as device driver data, and calls `xrs700x_switch_register()`. Register reads write the high half of the target register to `XRS_MDIO_IBA1`, write the low half plus `XRS_IB_READ` to `XRS_MDIO_IBA0`, then read data from `XRS_MDIO_IBD`. Writes first place the 16-bit value in `XRS_MDIO_IBD`, then write high and low address halves with `XRS_IB_WRITE`. Remove and shutdown retrieve driver data and delegate to the shared switch teardown/shutdown helpers.

## Dependencies
The file depends on Linux MDIO, PHY, module, device tree, VLAN, `regmap`, and bitfield helpers. Its only local dependencies are `xrs700x.h` for common switch allocation/registration and chip info, and `xrs700x_reg.h` for the VLAN-register limit used by the regmap configuration.

## Integration Points
The MDIO driver integrates with the kernel MDIO bus through `mdio_module_driver()`, with device tree through `MODULE_DEVICE_TABLE(of, ...)`, and with the DSA switch core through the shared XRS700x driver. It is the transport-specific peer of any non-MDIO XRS700x frontend, while the common XRS700x module owns switch behavior.

## Risks
The indirect MDIO protocol depends on exact address ordering and 16-bit truncation; any incorrect stride, endian assumption, or flag bit placement would corrupt register access. The callbacks report MDIO read/write errors but provide no retry or transaction locking beyond what the MDIO core supplies. Probe returns registration errors directly, including deferred availability of the common DSA driver.

## Test/Build Signals
Build requires the XRS700x DSA driver and MDIO/regmap support. Runtime signals include `Failed to initialize regmap` from probe, `xrs mdiobus_write returned` or `xrs mdiobus_read returned` from failed register transactions, successful OF matching for the compatible string, and successful DSA switch registration.
