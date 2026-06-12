# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rpm.h

## Purpose

This header describes the CN10K RPM/RPM2 register interface and declares the RPM MAC operation functions implemented in `rpm.c`. It is the local hardware contract that lets the generic CGX/RVU code program RPM devices without hard-coding register offsets elsewhere.

## Important APIs/Data Structures

- PCI identifiers `PCI_DEVID_CN10K_RPM`, `PCI_SUBSYS_DEVID_CNF10KB_RPM`, and `PCI_DEVID_CN10KB_RPM` distinguish RPM variants.
- Register macros cover CMR configuration, software interrupts, link configuration, MAC command configuration, pause/PFC quanta, statistics, FEC counters, PTP timestamp controls, and RPM2-specific CSR offsets.
- Bit macros such as `RPM_TX_EN`, `RPM_RX_EN`, `RPMX_RX_TS_PREPEND`, `RPMX_TX_PTP_1S_SUPPORT`, `RPMX_ONESTEP_ENABLE`, `RPM_PFC_CLASS_MASK`, and reset bits encode hardware control fields.
- Function declarations expose RPM callbacks for LMAC count/type/fifo length, RX/TX enable, pause/PFC, stats, FEC, PTP, loopback, reset, X2P reset, and RPM2 detection.

## Control Flow

- `rpm.c` includes this header through CGX/common include paths and uses the macros to build `rpm_mac_ops` and `rpm2_mac_ops`.
- `rvu_cgx.c` does not consume these macros directly for normal MAC operations; it calls the generic `mac_ops` callbacks that are backed by functions declared here.
- CN10K channel programming in `rvu_cn10k.c` uses `RPMX_CMRX_LINK_CFG` and related link base/range masks to program RPM channel ranges.

## Dependencies

- Linux bit helpers from `<linux/bits.h>`.
- Struct types in prototypes, such as `struct cgx_fec_stats_rsp`, come from mailbox/CGX headers included by translation units that include this file.
- Hardware field helper macros such as `GENMASK_ULL()` and `BIT_ULL()` are used throughout the definitions.

## Integration Points

- `rpm.c` is the primary consumer and implementer of this header.
- `rvu_cn10k.c` depends on RPM link-channel register definitions for programmable channel setup.
- CGX/RPM PCI discovery and `struct mac_ops` selection rely on the device ID definitions and `is_dev_rpm2()`.

## Risks

- Some macros are duplicated with the same value, including pause and statistics-related definitions. This is harmless for the compiler but increases maintenance risk.
- RPM2 offsets differ from RPM offsets for interrupts, channel masks, backpressure, and RX LMAC count; callers must use variant-aware helpers instead of raw macros when possible.
- Register offsets are hardware ABI. A wrong value can silently program an unrelated CSR.

## Test/Build Signals

- Build signal: `rpm.c` and `rvu_cn10k.c` compile with these macros and declarations without duplicate symbol or missing prototype warnings.
- Runtime signal: RPM and RPM2 devices should select the correct callback table and use correct interrupt/register offsets.
- Hardware signal: link channel, pause, PFC, PTP, FEC, and stats mailbox operations should reflect expected CSR behavior on CN10K and CN10KB variants.
