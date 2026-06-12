# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_register.h

## Purpose
`iavf_register.h` defines VF-visible register offsets and bit masks for the IAVF driver. It covers Admin Receive/Transmit Queue registers, reset status, interrupt dynamic control, interrupt cause, ITR registers, queue tail registers, and RSS hash configuration register windows.

## Important APIs/Data Structures
This header is macro-only. Important register macros include `IAVF_VF_ARQBAH1`, `IAVF_VF_ARQBAL1`, `IAVF_VF_ARQH1`, `IAVF_VF_ARQLEN1`, `IAVF_VF_ATQBAH1`, `IAVF_VF_ATQBAL1`, `IAVF_VF_ATQH1`, `IAVF_VF_ATQLEN1`, `IAVF_VFGEN_RSTAT`, `IAVF_VFINT_DYN_CTL01`, `IAVF_VFINT_DYN_CTLN1(_INTVF)`, `IAVF_VFINT_ICR0_ENA1`, `IAVF_VFINT_ICR01`, `IAVF_VFINT_ITRN1(_i, _INTVF)`, `IAVF_QRX_TAIL1(_Q)`, `IAVF_QTX_TAIL1(_Q)`, `IAVF_VFQF_HENA(_i)`, `IAVF_VFQF_HKEY(_i)`, and `IAVF_VFQF_HLUT(_i)`.

Associated `_SHIFT` and `_MASK` macros describe bit layout for queue enable/overflow/critical flags, reset state, interrupt enable, software interrupt trigger, ITR index, software ITR-index enable, admin queue interrupt cause, and writeback-on-ITR.

## Control Flow
There is no runtime control flow in this file. Runtime code uses these macros to calculate MMIO addresses and field values before calling register accessors such as `wr32()` or `writel()`. In the listed files, `iavf_txrx.c` uses `IAVF_VFINT_DYN_CTLN1()` and its masks to force writebacks, enable writeback-on-ITR, and re-enable interrupts with programmed ITR values.

## Dependencies
The masks use `IAVF_MASK()`, which is defined in `iavf_type.h` before this header is included there. Callers also depend on register accessor functions/macros from the wider driver and kernel IO APIs. The numeric offsets encode hardware ABI and must stay aligned with the VF register map.

## Integration Points
Admin queue setup code uses the ARQ/ATQ address, head, tail, and length registers. Interrupt code uses dynamic control, ICR, and ITR macros. Queue setup and packet paths use queue tail registers to notify hardware of Tx/Rx producer advancement. RSS configuration code can use HENA/HKEY/HLUT register windows when RSS register offload is available.

## Risks
Incorrect offsets or masks can cause writes to the wrong VF register or wrong bit field, leading to lost interrupts, broken AdminQ, stalled queues, or invalid RSS programming. The register macros assume the queue/vector index ranges documented in comments; callers must validate indices before use.

## Test/Build Signals
Build signals are mostly compile-time: users of these macros must see `IAVF_MASK()` and required bit helpers. Runtime validation comes from AdminQ initialization, interrupt delivery, queue tail updates, RSS programming, and Tx/Rx activity without hangs or reset loops.
