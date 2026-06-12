# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep/octep_regs_cnxk_pf.h

## Purpose
This header defines CNXK PF register offsets and bit masks for Octeon EP devices such as CN10K-family PFs. It is the CNXK counterpart to the CN9K register header and supplies register address macros for queue setup, interrupts, mailbox, SR-IOV ring mapping, firmware state, and PCIe endpoint config access.

## Important APIs/Data Structures
The file consists of macros. Important groups include `CNXK_SDP_R_IN_*()` input ring registers, `CNXK_SDP_R_OUT_*()` output ring registers including `CNXK_SDP_R_OUT_WMARK()`, interrupt moderation and ISM registers, PF/VF mailbox registers, EPF interrupt register arrays, interrupt mask bits, ring mapping registers, and `CNXK_PEMX_PFX_CSX_PFCFGX()` for constructing PCIe endpoint config addresses.

## Control Flow
No standalone control flow is implemented. The macros are evaluated by chip-specific PF setup and interrupt code to program hardware rings, enable/disable queues, ack interrupts, configure mailbox register pointers, and calculate indirect PCIe config addresses.

## Dependencies
It relies on kernel bit macros such as `BIT_ULL` and on C expression macros. It is included by CNXK PF hardware implementation files that are selected by `octep_device_setup()` for CN10K-class PCI IDs.

## Integration Points
Generic PF TX/RX queue allocation depends on chip setup populating queue register pointers from this header. PF/VF mailbox setup uses the CNXK mailbox data register families. Non-IOQ interrupt allocation and polling depend on `CNXK_NUM_NON_IOQ_INTR`, EPF interrupt register offsets, and OEI mailbox/heartbeat bits.

## Risks
The CNXK register map differs subtly from CN9K, especially RINFO bit widths, function select bit positions, output queue watermark, OEI interrupt block spacing, and number of non-IOQ interrupts. The `CNXK_SDP_IN_RING_TB_MAP()` macro references `CNXK_SDP_N_RING_TB_MAP_START`, which is not defined in this header. Like CN9K, some VF interrupt indexed macros use addition with `CNXK_BIT_ARRAY_OFFSET` rather than multiplication, requiring hardware-level confirmation.

## Test/Build Signals
Compile-time signal is successful CNXK PF object build. Runtime signals include successful CN10K-family probe, correct ring count and SR-IOV topology, queue enable/disable behavior, mailbox interrupts, heartbeat/control mailbox events, and clean operation under MSI-X.
