# Research: sources/linux/drivers/phy/mediatek/phy-mtk-ufs.c

## Purpose
`phy-mtk-ufs.c` implements a compact MediaTek UFS MPHY provider. It exposes a single generic PHY that enables two clocks and switches the MPHY between active state and deep hibernation by programming MPHY power, isolation, CDR, squelch, and DIFZ force bits.

## Important APIs and Data Structures
- `struct ufs_mtk_phy` stores the device pointer, mapped MMIO base, and two bulk clocks.
- `ufs_mtk_phy_clk_init()` names and acquires the `unipro` and `mp` clocks.
- `ufs_mtk_phy_set_active()` releases PLL, CDR, RX squelch, and DIFZ force controls for operation.
- `ufs_mtk_phy_set_deep_hibern()` performs the inverse sequence to force DIFZ, disable RX squelch, isolate/power down CDR and PLL, and leave the PHY in hibernation.
- Public generic PHY operations are `ufs_mtk_phy_power_on()` and `ufs_mtk_phy_power_off()`.
- Probe maps the first MMIO resource, creates one PHY with `ufs_mtk_phy_ops`, stores driver data, and registers `of_phy_simple_xlate`.

## Control Flow
- On probe, the driver allocates `struct ufs_mtk_phy`, maps registers with `devm_platform_ioremap_resource()`, initializes clocks, creates the generic PHY, and registers the OF provider.
- Power-on prepares and enables both clocks. If clocks enable successfully, `ufs_mtk_phy_set_active()` releases PLL power/isolation, CDR power/isolation, RX squelch force, waits one microsecond, and clears the DIFZ force bit.
- Power-off first calls `ufs_mtk_phy_set_deep_hibern()` to force the link into hibernation-related analog states, then disables and unprepares the clocks.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, platform driver, clocks, MMIO, module/device ID support, and delay helpers.
- Register access helpers are provided by the included `phy-mtk-io.h`.
- Device matching is limited to `mediatek,mt8183-ufsphy` in this file.

## Integration Points
- UFS host/controller code obtains the PHY through the OF PHY provider and calls the generic PHY power operations around link use.
- Device tree must provide the MMIO resource and `unipro`/`mp` clocks expected by `ufs_mtk_phy_clk_init()`.
- The driver has no custom xlate arguments; `of_phy_simple_xlate` returns the single PHY instance.

## Risks
- The active and hibernation sequences rely on precise bit ordering. Reordering PLL/CDR isolation and power operations can leave analog blocks in an invalid state.
- Clock enable failure aborts power-on before register programming; callers must handle the returned error.
- The driver does not implement `.init`, `.exit`, `.set_mode`, or reset handling, so all hardware state transitions are concentrated in power-on/off.
- Only one compatible string is declared; similar MPHY revisions would need explicit review before reuse.

## Test and Build Signals
- Compile coverage requires generic PHY, platform device, clock, and MMIO support.
- Probe should fail cleanly on missing MMIO or missing clocks and should register exactly one PHY provider on valid DT.
- Runtime signals are successful clock enable/disable around UFS link bring-up and absence of UFS hibernation/activation errors.
- Hardware validation should check repeated power-on/power-off cycles, deep hibernation entry/exit, and behavior after clock enable failures.
