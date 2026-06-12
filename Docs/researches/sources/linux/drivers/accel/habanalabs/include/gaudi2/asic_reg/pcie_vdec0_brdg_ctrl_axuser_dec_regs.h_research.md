# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_vdec0_brdg_ctrl_axuser_dec_regs.h

## Purpose
This header defines the AXUSER override/configuration registers for the decoder-facing port of the `PCIE_VDEC0_BRDG_CTRL` bridge. It lets software control metadata attached to AXI transactions emitted by the DEC path.

## Important APIs/Data Structures
The block exports the standard AXUSER set: `HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`, `E2E_COORD`, read/write override low/high words, and local-bus controls `LB_COORD`, `LB_LOCK`, `LB_RSVD`, `LB_OVRD`. The structure is a fixed policy record for transaction attributes rather than data movement itself.

## Control Flow
Software configures these registers before traffic is expected on the DEC bridge path. Once programmed, the bridge uses the selected AXUSER metadata for subsequent high-bandwidth and local-bus accesses. There is no local status path in this header, so verification must use broader bridge error or traffic observation registers.

## Dependencies
This file is one of several sibling AXUSER headers for the same bridge, alongside `msix_vcd`, `msix_l2c`, `msix_nrm`, and `msix_abnrm`. It complements the main bridge control and mask headers that define interrupts and legality enforcement.

## Integration Points
Bridge initialization code integrates here when it needs decoder transactions to carry specific ASID, MMU bypass, ordering, snoop, QoS, or override attributes. It is especially relevant when the PCIe-to-decoder path interacts with an IOMMU or coherency fabric.

## Risks
AXUSER policy errors are subtle and serious. Wrong ASID or MMU bypass can redirect translations, wrong ordering/no-snoop settings can break coherency expectations, and misuse of override registers can hide the root cause of downstream access violations reported by the bridge.

## Test/Build Signals
Build signal is just macro resolution. Runtime validation would usually come indirectly from successful decoder traffic, expected bridge interrupt behavior, and the absence of AXI violation reports when DEC transactions traverse the bridge with the configured attributes.
