# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cnxk.h

## Purpose
Provides the CNXK virtual-function register map for the Octeon EP VF Ethernet driver. It mirrors the CN9K queue/mailbox model while adding CNXK-specific registers such as input-ring error type and output-ring watermark.

## Important APIs/Data Structures
- `CNXK_VF_CONFIG_*` constants define PCI configuration-space offsets.
- `CNXK_VF_RING_OFFSET` gives the per-ring MMIO stride.
- `CNXK_VF_SDP_R_IN_*()` macros compute input queue addresses, including `CNXK_VF_SDP_R_ERR_TYPE()`.
- `CNXK_VF_SDP_R_OUT_*()` macros compute output queue addresses, including `CNXK_VF_SDP_R_OUT_WMARK()`.
- `CNXK_VF_R_IN_CTL_*`, `CNXK_VF_R_OUT_CTL_*`, and mailbox interrupt bits define the bit-level control contract for queue setup and mailbox notification.

## Control Flow
The file is declarative. Hardware-specific setup code computes register addresses with `ring` arguments and then programs descriptor base, ring size, enable, doorbell, interrupt thresholds, and mailbox registers.

## Dependencies
Uses Linux bit macros such as `BIT_ULL()` and standard integer constants. Consumers must provide MMIO read/write helpers and ring-number validation.

## Integration Points
This header integrates with CNXK-specific VF hardware operations that initialize `octep_vf_iq` and `octep_vf_oq` MMIO register pointers. The mailbox definitions are also consumed by VF mailbox setup and interrupt handling.

## Risks
- CNXK output enable offset differs from CN93 because a watermark register occupies `0x10160`; using the wrong header would program the wrong register.
- Error-type and watermark registers require chip-specific handling; missing reads or writes can hide hardware faults or alter flow control behavior.
- Ring-number inputs are not range-checked by these macros.

## Test/Build Signals
Build coverage comes from compiling the CNXK Octeon EP VF support. Runtime confidence requires CNXK probe, queue bring-up, mailbox exchange, and successful TX/RX traffic without MMIO fault logs.
