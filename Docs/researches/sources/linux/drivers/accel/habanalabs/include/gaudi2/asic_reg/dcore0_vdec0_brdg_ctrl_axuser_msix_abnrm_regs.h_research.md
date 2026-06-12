# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_vdec0_brdg_ctrl_axuser_msix_abnrm_regs.h

## Purpose
Declares the AXUSER-sideband register bank for the VDEC0 bridge-control client `MSIX_ABNRM`. The names follow the standard Gaudi2 AXUSER schema with ASID, ordering and snoop control, QoS, coordination metadata, and explicit HB or LB override words.

## Important APIs/Data Structures
The interface is the `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_*` family for one specific bridge client. The implied data structure is a per-client sideband attribute record consumed by bridge-generated traffic. The header exports 19 address macros over the range `0x41E3B00`-`0x41E3B4C`; representative entries are `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_ASID`, `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_MMU_BP`, `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_STRONG_ORDER`, `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_NO_SNOOP`, `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_WR_REDUCTION`, `mmDCORE0_VDEC0_BRDG_CTRL_AXUSER_MSIX_ABNRM_HB_RD_ATOMIC`.

## Control Flow
Programming flow is inferred to be: set transaction identity and attributes, optionally load override words, and then let the VDEC bridge emit traffic with those staged sideband values.

## Dependencies
Depends on bridge-control code and on shared AXUSER field semantics reused across other Gaudi2 blocks.

## Integration Points
Integrates with client-specific bridge traffic shaping and privilege or ordering propagation for decoder or MSI-X related traffic.

## Risks
The main hazards are selecting the wrong client bank and misprogramming security-sensitive ordering or attribute bits. These headers are intentionally similar, so copy-paste errors are plausible.

## Test/Build Signals
Build signal is limited to inclusion. Runtime signal is client-specific traffic behavior after the sideband bank is updated.
