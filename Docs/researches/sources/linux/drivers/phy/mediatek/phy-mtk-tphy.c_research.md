# Research: sources/linux/drivers/phy/mediatek/phy-mtk-tphy.c

## Purpose
`phy-mtk-tphy.c` implements the MediaTek T-PHY generic PHY provider for multi-protocol PHY instances. It supports USB2, USB3, PCIe, SATA, and SGMII-oriented type switching, with version-specific register bank layouts for V1, V2, and V3 hardware and per-SoC tuning data.

## Important APIs and Data Structures
- `struct mtk_phy_pdata` describes SoC behavior: PHY IP version, slew-rate calibration defaults, RX sensitivity workaround, 48 MHz to 26 MHz PLL workaround, and software efuse support.
- `struct mtk_phy_instance` stores one child PHY: `struct phy *`, mapped port base, U2 or U3 register-bank pointers, two optional clocks, DT-provided tuning values, type-switch regmap state, efuse values, and flags such as BC1.2 and forced USB mode.
- `struct mtk_tphy` is the controller-level object containing shared SIF base, platform data, child instances, and slew calibration parameters.
- Generic PHY operations are `mtk_phy_init()`, `mtk_phy_exit()`, `mtk_phy_power_on()`, `mtk_phy_power_off()`, and `mtk_phy_set_mode()`.
- Device-tree translation is handled by `mtk_phy_xlate()`, which validates the phandle cell type, assigns banks, reads efuse and tuning properties, applies optional type switching, and returns the selected `struct phy`.
- Debugfs support conditionally exposes type and tuning/efuse knobs for USB2 and USB3/PCIe instances.

## Control Flow
- Probe allocates the controller, reads match data, counts child nodes, optionally maps shared V1 SIF resources, loads slew calibration defaults or DT overrides, then creates one `struct phy` per child node with mapped child registers and optional `ref`/`da_ref` clocks.
- `mtk_phy_xlate()` is the key configuration entry. The client phandle must provide one PHY type cell. The function finds the matching child, validates the type, initializes V1 or V2/V3 bank pointers, reads optional software efuse cells, parses per-instance properties, sets the hardware type mux if present, and creates debugfs files.
- `mtk_phy_init()` enables clocks, applies software efuse overrides, then dispatches to role-specific initialization: USB2 tuning and PLL setup, USB3 analog/digital setup, PCIe initialization, SATA register tuning, or SGMII type-mux-only handling.
- USB2 power-on asserts VBUS/AVALID state and runs high-speed slew-rate calibration unless a fixed eye source was supplied or calibration parameters are unavailable. Power-off clears VBUS/AVALID and marks session end.
- PCIe power-on/off toggles reset bits in the U3 chip bank. SATA only has initialization-time tuning in this file.
- USB2 mode switching writes IDDIG force/value bits for device, host, or OTG modes.

## Dependencies
- Kernel frameworks visible from includes: generic PHY, platform driver, device tree, clocks, regmap/syscon, nvmem consumer, debugfs, delays, and MMIO polling.
- The file uses `dt-bindings/phy/phy.h` values such as `PHY_TYPE_USB2`, `PHY_TYPE_USB3`, `PHY_TYPE_PCIE`, `PHY_TYPE_SATA`, and `PHY_TYPE_SGMII`.
- Register access helpers come from the included `phy-mtk-io.h`.
- Optional syscon integration uses the `mediatek,syscon-type` phandle to update the multi-function PHY type switch.

## Integration Points
- Client drivers acquire child PHYs through the OF PHY provider registered with `devm_of_phy_provider_register()` and pass the desired PHY type in the phandle argument.
- Device tree controls compatible-specific behavior through match data and child properties such as `mediatek,bc12`, `mediatek,eye-src`, `mediatek,eye-vrt`, `mediatek,eye-term`, `mediatek,intr`, `mediatek,discth`, `mediatek,pre-emphasis`, `mediatek,force-mode`, and optional nvmem cells.
- The driver integrates with the clock framework through per-instance `ref` and `da_ref` bulk clocks.
- Debugfs attaches under each generic PHY debugfs directory and can inspect or override selected tuning fields.

## Risks
- Register programming is highly order dependent. USB2 calibration, PLL switching, PCIe reset release, and SATA analog tuning use fixed sequences and delays.
- `mtk_phy_xlate()` mutates `instance->type` and parses properties when a client first translates the PHY, so incorrect or repeated phandle usage can change later behavior for a shared instance.
- Software efuse support disables hardware auto-load before writing replacement values. Bad nvmem data or incorrect DT cell names can silently leave hardware defaults active or force bad impedance/intr settings.
- The type switch is optional and masked by `type_sw_index * BITS_PER_BYTE`; wrong syscon arguments can route a physical lane to the wrong protocol.
- Some tuning properties use zero as "not supplied", so legitimate zero-valued overrides cannot be expressed by those DT properties.
- Debugfs writes directly change PHY register fields without broader PHY state coordination.

## Test and Build Signals
- Built as the `mtk-tphy` platform driver when the MediaTek T-PHY Kconfig entry selects this source elsewhere in the tree.
- Compile coverage needs generic PHY, platform device, OF, clock, regmap/syscon, nvmem, and optional debugfs configurations.
- Probe-time signals include successful child resource mapping, optional shared SIF mapping for V1, clock lookup, type-switch regmap resolution, and OF provider registration.
- Runtime validation should cover each phandle type, USB2 host/device/OTG mode switching, USB2 slew calibration with and without fixed `eye-src`, PCIe reset toggling, SATA initialization, software efuse paths, and debugfs read/write behavior when `CONFIG_DEBUG_FS` is enabled.
