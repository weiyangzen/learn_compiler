# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h

## Purpose
This header defines AXUSER policy registers for the abnormal MSI-X path of the PCIe video-decoder bridge. It specializes transaction tagging for the bridge flow that reports abnormal interrupt traffic.

## Important APIs/Data Structures
Like the other AXUSER blocks, it exports 19 policy registers spanning high-bandwidth attributes (`HB_ASID`, `HB_MMU_BP`, ordering, snoop, QoS, core, override words) and local-bus attributes (`LB_COORD`, `LB_LOCK`, `LB_RSVD`, `LB_OVRD`). The only distinguishing feature is the target path: `MSIX_ABNRM`.

## Control Flow
Software should program these attributes during bridge initialization or interrupt-path setup, before abnormal MSI-X writes occur. After that, the bridge uses the selected policy whenever it emits abnormal MSI-X traffic.

## Dependencies
This block depends conceptually on the main `pcie_vdec0_brdg_ctrl_regs.h` interrupt and mask registers, because it only makes sense as metadata for one of the bridge's interrupt-producing outputs. It is one of a family of near-identical AXUSER headers.

## Integration Points
Interrupt-routing code that distinguishes normal versus abnormal MSI-X signaling integrates here. It is part of the bridge's quality-of-service and isolation story rather than its core enable/disable logic.

## Risks
Because this path is for abnormal events, mistakes can erase valuable fault information. Misconfigured AXUSER or local-bus attributes may prevent abnormal MSI-X writes from reaching software or may make them violate protection/coherency rules exactly when the system is already handling an error.

## Test/Build Signals
There are no direct tests in the header. Runtime evidence would come from successful abnormal MSI-X delivery during injected bridge fault scenarios and the absence of additional bridge AXI violations attributable to the abnormal interrupt path.
