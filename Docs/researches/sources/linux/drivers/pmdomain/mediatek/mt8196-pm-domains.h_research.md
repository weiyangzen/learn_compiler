# Research: sources/linux/drivers/pmdomain/mediatek/mt8196-pm-domains.h

## Purpose
This header describes MT8196 power domains for both direct SCPSYS control and hardware-voter controllers used by the generic MediaTek PM-domain driver.

## Important APIs/Data Structures
`scpsys_domain_data_mt8196[]` defines direct-control domains including modem, connectivity, USB/DP/PCIe PHY/MAC, audio, and ADSP blocks. It uses MT8196-specific ACK bits, status offsets, external buck isolation, RTFF types, modem power sequencing, and SRAM isolation flags. `scpsys_hwv_domain_data_mt8196[]` and `hfrpsys_hwv_domain_data_mt8196[]` define hardware-voter domains such as `mm-proc-dormant`, `ssrsys`, video, display, MML, MM infra, CSI, and DSI PHY domains. Three `struct scpsys_soc_data` exports cover direct SCPSYS, HWV SCP, and HWV HFRP controllers.

## Control Flow
There is no executable code in this header. `mtk-pm-domains.c` matches one of three MT8196 compatibles and chooses either direct-control or hardware-voter flow based on the exported `.type`. Direct domains use `scpsys_power_on/off()`, while HWV domains use `scpsys_hwv_power_on/off()`.

## Dependencies
The header depends on `mtk-pm-domains.h`, MT8196 power binding IDs, hardware-voter register conventions, access-controller ordering for direct domains, and DT using the correct compatible for each controller instance.

## Integration Points
Direct-control domains integrate with regulator, clock, RTFF save/restore, modem-specific, and secure infra-power SMC paths in the generic driver. HWV data integrates with atomic-safe genpd operations and low-power subsystem clocks. Multiple exported SoC data objects allow separate DT nodes for SCPSYS and HWV controllers.

## Risks
This is the most structurally complex header in the group. Mixing direct and HWV binding IDs or compatibles can route a domain to the wrong power sequence. RTFF and modem flags change register ordering, so incorrect flags can lock hardware. HWV register offsets and bit numbers must match firmware/hardware exactly.

## Test/Build Signals
Build signal is successful `mtk-pm-domains.o` compilation with all three data exports referenced. Runtime validation should probe all relevant MT8196 controller nodes, create both direct and HWV genpds, exercise USB/PCIe/audio/ADSP/media domains, and verify no HWV busy/start/ACK timeout messages.
