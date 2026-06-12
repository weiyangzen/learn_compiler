# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_hw_autogen.h

## Purpose
`ice_hw_autogen.h` is a machine-generated hardware register map for the ICE driver. It defines MMIO offsets, indexed register address formulas, field shifts, and field masks for AdminQ/mailbox queues, DCB, Rx/Tx queues, interrupts, reset/status, NVM, Flow Director/RSS, statistics, PTP/timing, power management, PCI config access, and E830-specific extensions.

## Important APIs/Data Structures
- This file defines macros only; it has no functions or structs.
- Register address macros include direct offsets such as `PF_FW_ATQLEN`, `GLGEN_RSTAT`, `PFINT_OICR`, and indexed formulas such as `GLINT_DYN_CTL(_INT)`, `QRX_CONTEXT(_i, _QRX)`, `GLPRT_GORCL(_i)`, and `E830_PRTTSYN_TXTIME_H(_i)`.
- Field masks and shifts use `ICE_M()`, `BIT()`, and `GENMASK()` conventions, for example `PF_FW_ATQLEN_ATQENABLE_M`, `GLINT_DYN_CTL_ITR_INDX_M`, and `GLQF_FD_SIZE_FD_GSIZE_M`.
- Some macros select E800 versus E830 registers or masks based on `hw->mac_type`, such as `GL_MDET_TX_TCLAN_BY_MAC(hw)`.

## Control Flow
There is no runtime control flow. The macros are expanded by driver code when reading, writing, or composing values for hardware registers.

## Dependencies
- Depends on basic kernel bit macro support and ICE's `ICE_M()` field-mask helper being defined before use.
- Assumes hardware families matching the generated register definitions, including E800 and E830 variants.
- Consumed by low-level ICE modules that implement AdminQ, interrupts, queue setup, reset, statistics, flow director, PTP, mailbox, and power management.

## Integration Points
- AdminQ setup uses `PF_FW_*`, `PF_MBX_*`, and `PF_SB_*` queue base/head/tail/length registers.
- Interrupt setup and service paths use `GLINT_*`, `PFINT_*`, `QINT_*`, `VPINT_*`, and `VFINT_*`.
- LAN queue setup uses `QRX_*`, `QTX_*`, `PFLAN_TX_QALLOC`, `VPLAN_*`, and context-control macros.
- PTP and timing code uses `GLTSYN_*`, `PFHH_SEM`, `PFTSYN_SEM`, `GLHH_*`, and E830 PTM/TXTIME registers.
- Statistics code uses `GLPRT_*`, `GLV_*`, and related counter macros.
- NVM/reset paths use `GLNVM_*`, `GLGEN_*`, `PFGEN_*`, and reset status/control bits.

## Risks
- Because the file is generated, manual edits risk diverging from hardware specifications and should be avoided.
- Register formulas and masks are hardware ABI. Incorrect constants can corrupt unrelated registers or misprogram queues/interrupts.
- E800/E830 mask width differences are explicit in several definitions; using the wrong mask can truncate or overread counters/resources.
- Indexed macros expose maximum-index comments for some registers but do not enforce bounds.

## Test/Build Signals
- Build failures usually indicate missing bit helper definitions or changed macro names expected by other driver files.
- Functional validation is indirect: AdminQ bring-up, MSI-X configuration, queue enablement, VF mailbox behavior, statistics reads, PTP operation, NVM access, and reset handling all exercise this header.
- Static analysis should treat it as generated data and focus on consumers' index bounds and family-specific register selection.
