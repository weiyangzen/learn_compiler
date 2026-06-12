# Research: sources/linux/drivers/net/ethernet/realtek/Kconfig

## Purpose

This Kconfig file defines the Realtek Ethernet vendor menu and build options for legacy 8139 drivers, the r8169 family driver, optional r8169 LED control, and the RTASE automotive PCIe driver.

## Important APIs/Data Structures

- `NET_VENDOR_REALTEK` gates visibility of Realtek Ethernet driver options and depends on PCI.
- `8139CP` enables the RTL-8139C+ driver and selects `CRC32` and `MII`.
- `8139TOO` enables RTL-8129/8130/8139 support and selects `CRC32` and `MII`.
- `8139TOO_PIO`, `8139TOO_TUNE_TWISTER`, `8139TOO_8129`, and `8139_OLD_RX_RESET` tune optional 8139too behavior.
- `R8169` enables Realtek 8169/8168/8101/8125 support and selects firmware loading, CRC32, PHYLIB, and REALTEK_PHY.
- `R8169_LEDS` enables r8169 LED class support when netdev LED trigger and LED class linkage constraints are satisfied.
- `RTASE` enables the Realtek automotive switch PCIe interface driver and selects CRC32 and PAGE_POOL.

## Control Flow

- Kconfig evaluates the vendor gate first; driver prompts are visible only inside `if NET_VENDOR_REALTEK`.
- Each driver symbol controls whether its corresponding Makefile object is disabled, built-in, or modular.
- Optional boolean symbols refine code compiled inside the selected drivers.

## Dependencies

- Depends on PCI for the vendor gate and individual drivers.
- Selects subsystem dependencies consumed by the listed source files: MII for 8139 drivers, FW_LOADER/PHYLIB/REALTEK_PHY for r8169, LED trigger support for r8169 LEDs, and PAGE_POOL for RTASE.

## Integration Points

- The sibling Makefile consumes `CONFIG_8139CP`, `CONFIG_8139TOO`, `CONFIG_R8169`, `CONFIG_R8169_LEDS`, and `CONFIG_RTASE`.
- The options determine module names documented in help text: `8139cp`, `8139too`, `r8169`, and `rtase`.
- `R8169_LEDS` controls whether `r8169_leds.o` is linked into the `r8169` composite object.

## Risks

- Dependency changes can create invalid link combinations, especially `R8169_LEDS` with built-in r8169 and modular LED class support.
- Optional 8139too booleans change hardware access strategy and recovery behavior, so defaults affect legacy hardware compatibility.
- Help text and Kconfig selections should stay aligned with Makefile object wiring and driver capabilities.

## Test/Build Signals

- Build signal: each tristate driver should build as `y` or `m` with its selected dependencies.
- Config signal: disabling `NET_VENDOR_REALTEK` should hide all Realtek driver prompts.
- LED signal: `CONFIG_R8169_LEDS=y` should add `r8169_leds.o` only when LED trigger dependencies are met.
- Optional-path signal: toggling 8139too booleans should compile the corresponding conditional code paths.
