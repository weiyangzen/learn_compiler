# Research: sources/linux/drivers/pmdomain/mediatek/mt8188-pm-domains.h

## Purpose
This header provides MT8188 direct-control SCPSYS domain data for the generic MediaTek power-controller driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8188[]` covers GPU, PCIe/CSI/ethernet, HDMI, ADSP, audio, VPP/VDOSYS, DP/eDP, video codec, image, camera, and VCORE-related domains. Named domains include `mfg0`-`mfg4`, `pextp_mac_p0`, `pextp_phy_top`, `pextp_csirx_top`, `ether`, `hdmi_tx`, `adsp_ao`, `adsp_infra`, `adsp`, `audio`, `audio_asrc`, `vppsys0`, `vdosys0`, `vdosys1`, `dp_tx`, `edp_tx`, `vppsys1`, `wpe`, `vdec0`, `vdec1`, `venc`, `vcore`, `img_main`, `dip`, `ipe`, `cam_vcore`, `cam_main`, `cam_suba`, and `cam_subb`. `mt8188_scpsys_data` publishes the table and bus-protection block order.

## Control Flow
This is a data-only include. `mtk-pm-domains.c` selects it through `mediatek,mt8188-power-controller`, maps access controllers, creates one genpd per DT child, and applies common direct-control sequencing.

## Dependencies
The header depends on MT8188 binding IDs, shared SCPSYS structs and capability flags, and DT access-controller ordering matching `scpsys_bus_prot_blocks_mt8188[]`. Domains marked with `MTK_SCPD_DOMAIN_SUPPLY` also depend on `domain` regulators.

## Integration Points
MT8188 has many multimedia and camera domains with layered bus protection, so this table is central to display, camera, codec, and GPU drivers through genpd. Always-on and external-buck isolation flags integrate with generic driver branches for domains that must stay available or synchronize external supplies.

## Risks
The size of the table makes copy/paste and mask-order mistakes likely. Domain names mix underscores with binding-specific IDs; consumers must rely on numeric binding IDs, not names. Incorrect default-off or always-on flags can cause boot regressions or unnecessary power draw.

## Test/Build Signals
Compile `mtk-pm-domains.o` to catch syntax and symbol drift. Runtime checks should cover provider registration, access-controller count, optional regulators, display/camera/video/GPU transitions, and absence of SRAM or bus-protection timeouts.
