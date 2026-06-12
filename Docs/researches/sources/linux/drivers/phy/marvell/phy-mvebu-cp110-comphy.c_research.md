# Research: sources/linux/drivers/phy/marvell/phy-mvebu-cp110-comphy.c

## Purpose
- Implements the Armada CP110 COMPHY provider for multiple SerDes lanes and ports.
- Prefers firmware SMC configuration for USB3, SATA, PCIe, and Ethernet modes, with a Linux legacy fallback for selected Ethernet modes.

## Important APIs/Data Structures
- `mvebu_comphy_cp110_modes[]` is the authoritative lane/port/mode/submode table, including mux and firmware mode encodings.
- `struct mvebu_comphy_priv` holds the COMPHY register base, system-controller regmap, clocks, device pointer, and physical base passed to firmware.
- `struct mvebu_comphy_lane` stores lane id, requested mode/submode, and selected port.
- `mvebu_comphy_smc()` wraps `arm_smccc_smc()` and normalizes firmware return codes.
- `mvebu_comphy_ops` implements `.set_mode`, `.power_on`, and `.power_off`.

## Control Flow
- Probe obtains the system-controller regmap and MMIO resource, tries to enable management/domain/core/AXI clocks, records the physical base, creates child PHYs from `reg`, and registers a custom xlate function.
- `mvebu_comphy_xlate()` uses phandle argument 0 as the port and stores it in lane private data.
- `set_mode` normalizes 1000Base-X to SGMII, validates that firmware has a mode mapping, records mode/submode, and defaults PCIe width to x1.
- Power-on builds a firmware parameter from mode, port, Ethernet speed, or PCIe width and calls `COMPHY_SIP_POWER_ON`. If firmware cannot configure the lane, it falls back to legacy mux programming and Linux register sequences for SGMII/2500Base-X/RXAUI/10GBase-R.
- Power-off tries `COMPHY_SIP_POWER_OFF` and falls back to legacy reset and selector clearing.

## Dependencies
- Uses generic PHY, OF child nodes, syscon/regmap, Arm SMCCC, clocks, platform MMIO, and polling helpers.
- Firmware support is expected for the full mode matrix; legacy code only covers Ethernet SerDes modes.

## Integration Points
- Consumers provide lane and port via DT phandles and call generic PHY `set_mode()`.
- Firmware, bootloader configuration, and Linux fallback code all intersect in this driver.

## Risks
- Firmware support gaps can expose only the limited legacy fallback.
- Clock initialization failures other than probe defer are tolerated with a warning for DT compatibility.
- Invalid lane/port/mode combinations return `-EINVAL` or `-ENOTSUPP`.
- The driver deliberately avoids powering off lanes at probe to preserve bootloader or firmware configuration.

## Test/Build Signals
- OF compatible `marvell,comphy-cp110` and `MODULE_DEVICE_TABLE` are build/autoload signals.
- Runtime signals include SMC success, or fallback warnings followed by successful PLL/RX initialization without timeout.
