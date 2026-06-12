# Research: sources/linux/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_regs_cn9k.h

## Purpose
Defines CN93xx virtual-function PCI, SDP input-ring, output-ring, and mailbox register offsets for the Octeon EP VF Ethernet driver. The file is a chip-specific register map used by lower-level hardware setup code to program queue rings and PF/VF mailbox signaling.

## Important APIs/Data Structures
- `CN93_VF_CONFIG_*` constants name PCI configuration-space offsets.
- `CN93_VF_RING_OFFSET` is the per-ring stride, `BIT_ULL(17)`.
- `CN93_VF_SDP_R_IN_*()` macros compute input queue control, enable, descriptor base, ring size, doorbell, count, interrupt, packet, and byte counter offsets.
- `CN93_VF_SDP_R_OUT_*()` macros compute output queue count, interrupt, buffer list base, size, doorbell, control, enable, packet, and byte counter offsets.
- `CN93_VF_R_IN_CTL_*` and `CN93_VF_R_OUT_CTL_*` define control/status bit positions for 64-byte input mode, read size, idle state, and error/interrupt behavior.
- `CN93_VF_SDP_R_MBOX_*()` macros expose PF-to-VF and VF-to-PF mailbox data and interrupt registers.

## Control Flow
There is no executable flow. Runtime code includes this header and selects offsets by ring number through the register-address macros. The intended flow is: select a ring, compute its register address using the macro, then access it via MMIO helpers in the platform-specific setup code.

## Dependencies
The macros depend on kernel bit helpers such as `BIT_ULL()`. They are normally consumed after inclusion through the driver main or chip-specific source files that already include Linux kernel headers.

## Integration Points
The register names correspond to fields populated in VF queue structures, such as input queue doorbell/count registers and output queue credit/sent registers. Hardware operation tables for CN9K devices use these values when setting up IQ/OQ registers and mailbox registers.

## Risks
- Incorrect ring stride or base offsets would direct MMIO operations to the wrong queue or mailbox register.
- The input control mask enables 64-byte instructions and read-size bits; mismatches with descriptor format can break transmit.
- Mailbox interrupt bit definitions are shared synchronization points with PF firmware and must match hardware documentation.

## Test/Build Signals
This header is compile-validated when the Octeon EP VF driver is built. There are no standalone tests; useful signals are successful driver compilation, successful queue setup on CN93 hardware, and absence of mailbox or queue MMIO errors during probe.
