# Research: sources/linux/drivers/ata/ahci_dm816.c

## Purpose
`ahci_dm816.c` is the TI DaVinci DM816 AHCI platform driver. It configures the DM816 SATA PHY based on the external reference clock, applies a softreset workaround for direct-attached devices on PMP-capable ports, and otherwise delegates to the generic AHCI platform layer.

## Important APIs/Data Structures
- `pll_mpy_table[]`: allowed PLL multiplier encodings for the DM816 PHY.
- `ahci_dm816_get_mpy_bits()`: converts reference clock rate into an index into `pll_mpy_table[]`.
- `ahci_dm816_phy_init()`: validates clock availability, computes the multiplier, programs port0 and port1 PHY control registers, and enables PLL for port0.
- `ahci_dm816_softreset()`: same PMP fallback pattern as DA850, retrying with `pmp = 0` on `-EBUSY`.
- `ahci_dm816_port_ops`: inherits from `ahci_platform_ops` and overrides only softreset.

## Control Flow
Probe obtains generic AHCI resources, enables them, runs `ahci_dm816_phy_init()`, and then activates the host with a DM816-specific `ata_port_info`. PHY init expects two clocks, uses the second one as the reference clock, rejects rates not divisible by 100, computes the multiplier index, writes the full control word for port0, and then writes a reduced configuration for port1.

After activation, most behavior is generic AHCI platform behavior. The only sustained specialization is the softreset override that compensates for direct-attached drives being misdetected when PMP probing is enabled.

## Dependencies
- Generic AHCI platform helpers.
- Linux clock framework through `clk_get_rate()`.
- libata softreset helper path via `sata_srst_pmp()` and `ahci_do_softreset()`.

## Integration Points
- Reuses `struct ahci_host_priv` clock list populated by `ahci_platform_get_resources()`.
- Integrates as a thin variant over `ahci_platform_ops`; it changes PHY programming and reset policy but not controller registration or PM behavior.
- The port-specific PHY register layout assumes the standard AHCI MMIO block plus DM816-specific PHY control offsets.

## Risks
- Probe depends on the second discovered clock being the reference clock; mismatched clock ordering would misprogram the PHY.
- Unsupported reference-clock rates fail probe outright.
- Like DA850, the PMP fallback is workaround logic that could become stale if controller behavior changes.

## Test/Build Signals
- Registration signals are `module_platform_driver(ahci_dm816_driver)` and the `ti,dm816-ahci` OF table.
- PM uses the stock platform suspend/resume pair via `SIMPLE_DEV_PM_OPS`.
- Runtime signals are successful PHY programming for both ports and reliable detection of direct-attached devices under the softreset fallback.
