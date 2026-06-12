# Research: sources/linux/drivers/phy/mediatek/phy-mtk-pcie.c

## Purpose
- Implements the MediaTek PCIe PHY provider for MT8195.
- Applies optional software-loaded eFuse calibration data to global and per-lane analog registers during PHY init.

## Important APIs/Data Structures
- `struct mtk_pcie_lane_efuse` stores TX PMOS, TX NMOS, RX impedance values, and per-lane support state.
- `struct mtk_pcie_phy_data` describes SoC lane count and whether software eFuse is supported.
- `struct mtk_pcie_phy` stores device, PHY handle, system-interface MMIO base, SoC data, eFuse enable state, global resistor selection, and per-lane eFuse data.
- `mtk_pcie_phy_ops` exposes `.init`.

## Control Flow
- Probe maps the named `"sif"` resource, creates a PHY, obtains match data, optionally reads NVMEM eFuse cells, stores private data, and registers a simple provider.
- `mtk_pcie_read_efuse()` treats missing NVMEM as optional, reads global `glb_intr`, allocates per-lane data, and reads `tx_lnN_pmos`, `tx_lnN_nmos`, and `rx_lnN` for each supported lane.
- Init exits early if software eFuse is disabled; otherwise it writes the global resistor selection and calls `mtk_pcie_efuse_set_lane()` for each lane.
- Per-lane programming updates TX PMOS, TX NMOS, and RX selection fields only when lane eFuse data was valid.

## Dependencies
- Uses generic PHY, platform MMIO by resource name, NVMEM consumer APIs, OF match data, and MediaTek MMIO helper macros.
- MT8195 data declares two lanes with software eFuse support.

## Integration Points
- PCIe controller consumers call `phy_init()` during bring-up and resume to restore analog settings after hardware reset.
- DT/NVMEM integration supplies optional calibration cells.

## Risks
- Missing NVMEM cells are optional only when the `nvmem-cells` property is absent; partial or zero data after enabling NVMEM produces errors, though non-defer/non-ENOMEM read failures are ignored by probe.
- Init only applies calibration and does not power or reset PCIe PHY logic.
- Resource name `"sif"` is required.

## Test/Build Signals
- `CONFIG_PHY_MTK_PCIE` builds this driver; compatible `mediatek,mt8195-pcie-phy` selects MT8195 data.
- Runtime validation is no eFuse read deferral, successful PHY provider registration, and PCIe link stability after init/resume.
