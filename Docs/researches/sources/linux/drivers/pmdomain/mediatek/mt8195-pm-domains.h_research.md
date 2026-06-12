# Research: sources/linux/drivers/pmdomain/mediatek/mt8195-pm-domains.h

## Purpose
This header provides MT8195 domain tables for the generic MediaTek SCPSYS PM-domain driver, covering PCIe, USB, CSI, Ethernet, ADSP, audio, GPU, display, video, image, and camera blocks.

## Important APIs/Data Structures
`scpsys_domain_data_mt8195[]` includes `pcie_mac_p0`, `pcie_mac_p1`, `pcie_phy`, `ssusb_pcie_phy`, `csi_rx_top`, `ether`, `adsp`, `audio`, `mfg0`-`mfg6`, `vppsys0`, `vdosys0`, `vppsys1`, `vdosys1`, `dp_tx`, `epd_tx`, `hdmi_tx`, `wpesys`, `vdec0`, `vdec1`, `vdec2`, `venc`, `venc_core1`, `img`, `dip`, `ipe`, `cam`, `cam_rawa`, `cam_rawb`, and `cam_mraw`. `mt8195_scpsys_data` exports the data with bus-protection block ordering.

## Control Flow
No functions are defined. `mtk-pm-domains.c` matches `mediatek,mt8195-power-controller`, instantiates genpds from DT child nodes, and executes common direct-control power sequences using the per-domain data.

## Dependencies
The header depends on MT8195 binding IDs, `mtk-pm-domains.h`, common register bit helpers, regmap access controllers, optional per-domain supplies, and correct DT child topology.

## Integration Points
Peripheral PHY and MAC domains use active-wakeup and always-on/default-off flags to express boot and runtime policy. GPU domains use supply-backed MFG entries. Display/video/camera domains rely on multi-step bus protection and feed downstream media drivers through genpd.

## Risks
MT8195 has many domains with shared status offsets and protection sequences; mask collisions are high-impact. Always-on or keep-default-off mismatches can cause either device failures or excess power. The table is compile-time data, so hardware validation is required for any mask change.

## Test/Build Signals
Build signal is successful `mtk-pm-domains.o` compilation. Runtime signals are clean MT8195 probe, correct access-controller phandle count, no regulator lookup failures for supply-backed domains, and stable operation of PCIe/USB/media/GPU consumers through suspend/resume and runtime PM.
