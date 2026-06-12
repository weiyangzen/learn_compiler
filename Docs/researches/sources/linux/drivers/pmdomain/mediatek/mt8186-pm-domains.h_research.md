# Research: sources/linux/drivers/pmdomain/mediatek/mt8186-pm-domains.h

## Purpose
This header describes MT8186 SCPSYS direct-control domains for the generic MediaTek PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8186[]` lists `mfg0` through `mfg3`, `ssusb`, `ssusb_p1`, `dis`, `img`, `img2`, `ipe`, `cam`, `cam_rawa`, `cam_rawb`, `venc`, `vdec`, `wpe`, `conn_on`, `csirx_top`, `adsp_ao`, `adsp_infra`, and `adsp_top`. It uses `scpsys_bus_prot_blocks_mt8186[]` for access-controller ordering and exports `mt8186_scpsys_data`.

## Control Flow
There are no functions. The generic driver matches `mediatek,mt8186-power-controller`, indexes this array by child-node `reg`, and executes common direct power sequencing with the table's status offsets, SRAM masks, bus-protection configuration, and flags.

## Dependencies
The file depends on `mtk-pm-domains.h`, MT8186 dt-binding IDs, common bit macros, and a DT layout that provides the expected access controllers and clocks per child domain.

## Integration Points
The table integrates USB, display, image, camera, video, connectivity, and ADSP blocks with genpd. Many non-root multimedia domains are marked `MTK_SCPD_KEEP_DEFAULT_OFF`, so boot-time behavior depends on the generic driver's handling of default-off domains. `adsp_top` uses SRAM isolation and active wakeup.

## Risks
Large groups of domains share status registers at `0x16c/0x170`, increasing the chance of mask collisions. Default-off flags must match firmware and consumer expectations. Bus-protection sequences touching multimedia controllers need correct access-controller order.

## Test/Build Signals
Build validation is successful `mtk-pm-domains.o` compilation. Runtime validation is clean probe of the MT8186 compatible, expected default-off warnings only when firmware left such domains enabled, and stable USB/display/camera/video/ADSP power cycling.
