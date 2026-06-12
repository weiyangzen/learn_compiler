# Research: sources/linux/drivers/pmdomain/mediatek/mt8189-pm-domains.h

## Purpose
This header defines MT8189 direct-control SCPSYS domains and protection masks for the generic MediaTek PM-domain driver.

## Important APIs/Data Structures
The file defines MT8189-specific SPM status registers, XPU status registers, and many protection register offsets/masks. `scpsys_domain_data_mt8189[]` includes `conn`, `audio`, ADSP domains, image/ISP/IPE, `vde0`, `ven0`, camera subdomains, `mdp0`, `disp`, `mm-infra`, `dp-tx`, `csi-rx`, `ssusb`, `mfg0`-`mfg3`, `edp-tx-dormant`, `pcie`, and `pcie-phy`. `mt8189_scpsys_data` exports the table and bus-protection block list.

## Control Flow
There are no functions. `mtk-pm-domains.c` matches `mediatek,mt8189-power-controller`, uses this file's register offsets for power-status polling, and runs direct-control power on/off sequences including two-stage bus protection for selected domains.

## Dependencies
The table depends on `mtk-pm-domains.h`, MT8189 binding IDs, access-controller phandles for the listed blocks, and correct DT child ordering. It also relies on the generic driver's support for per-domain `pwr_sta_offs` and `pwr_sta2nd_offs`.

## Integration Points
MT8189 uses several status windows (`SPM_PWR_STATUS`, MSB, and XPU), so this header integrates newer register layouts with the same generic driver. Some domains use SRAM isolation and inverted SRAM power-down flags. GPU domains may use `MTK_SCPD_DOMAIN_SUPPLY`, while connectivity and PCIe-related domains use active-wakeup or default-off policies.

## Risks
Multiple status-register banks raise the risk of reading the wrong ack bit. The `mm-infra` bus-protection policy is split by `BUS_PROT_IGNORE_SUBCLK`, so ordering matters relative to subsystem clocks. Names with hyphens must remain debug-only; binding IDs drive actual lookup.

## Test/Build Signals
Build signal is successful inclusion in `mtk-pm-domains.o`. Runtime signals are correct access-controller count, successful probe of `mediatek,mt8189-power-controller`, and exercised power transitions for display, camera, USB, PCIe, GPU, and ADSP domains without protection timeouts.
