# Research: sources/linux/drivers/phy/marvell/phy-berlin-sata.c

## Purpose
- Implements the Marvell Berlin SATA PHY provider for Berlin2 and Berlin2Q style SoCs.
- Exposes one generic PHY per child node and programs SATA PHY mode, request sizing, link width, and maximum generation during power-on.

## Important APIs/Data Structures
- `struct phy_berlin_priv` owns the shared register window, SATA clock, spinlock, PHY descriptors, PHY count, and SoC-specific PHY base offset.
- `struct phy_berlin_desc` binds a generic `struct phy` to a child `reg` index and the corresponding power-down bit.
- `phy_berlin_sata_reg_setbits()` selects an internal VSR register through `PORT_VSR_ADDR` and updates it through `PORT_VSR_DATA`.
- `phy_berlin_sata_ops` provides `.power_on` and `.power_off`; `phy_berlin_sata_phy_xlate()` maps phandle argument 0 to the matching child PHY.

## Control Flow
- Probe maps the shared MMIO resource, obtains the unnamed clock, counts available child PHY nodes, selects `BG2_PHY_BASE` or `BG2Q_PHY_BASE` from the compatible string, and creates one PHY per valid child `reg`.
- Power-on enables the clock, serializes access with `priv->lock`, clears the lane power-down bit, sets MBUS read/write request size to 128, programs 25 MHz SATA mode, Gen3 speed, 40-bit width, maximum PLL rate, and controller Gen3 speed.
- Power-off enables the clock only for register access, sets the lane power-down bit, then disables the clock.

## Dependencies
- Uses the generic PHY framework, OF child nodes, platform MMIO resources, Linux clocks, spinlocks, and raw `readl`/`writel`.
- Depends on DT children with valid `reg` values 0 or 1.

## Integration Points
- SATA controller consumers obtain the lane through the provider and phandle argument.
- Compatible strings select the internal PHY register base for Berlin2 versus Berlin2Q.

## Risks
- Clock enable return values are ignored in power paths.
- The internal VSR access is protected by a spinlock, but bad phandle arguments or bad child `reg` values prevent lane creation.
- Register programming assumes a 25 MHz reference and Gen3-capable link configuration.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(of, ...)` and `module_platform_driver()` identify it as a modular platform PHY driver.
- Runtime signals are successful probe, no invalid child-node errors, and SATA link training after PHY power-on.
