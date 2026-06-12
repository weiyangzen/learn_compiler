# Research: sources/linux/drivers/gpu/drm/amd/include/ivsrcid/nbio/irqsrcs_nbif_7_4.h

## Purpose

This header defines NBIF 7.4/NBIO interrupt source IDs for chip error, doorbell, RAS, ATHUB error, virtualization mailbox, power/slot events, and unsupported PCIe atomic operations.

## Important APIs/Data Structures

- Macros follow `NBIF_7_4__SRCID__NAME`.
- Error and RAS entries include `CHIP_ERR_INT_EVENT`, `RAS_CONTROLLER_INTERRUPT`, and `ERREVENT_ATHUB_INTERRUPT`.
- Virtualization mailbox entries include PF-to-VF and VF-to-PF valid/ack source IDs.
- PCIe/platform entries include doorbell during VDDGFX off, DPA, slot power change, unsupported atomic opcode, and atomic requester-disabled events.

## Control Flow

There is no control flow. NBIO interrupt code matches incoming source IDs to error, mailbox, RAS, doorbell, or platform-event handlers.

## Dependencies

The file has no includes and depends on the NBIF 7.4 hardware IV source assignment. Virtualization consumers must preserve PF/VF direction semantics encoded in the macro names.

## Integration Points

It integrates with AMDGPU NBIO interrupt handling, SR-IOV mailbox communication, RAS error reporting, ATHUB error propagation, PCIe/platform power-event handling, and doorbell wake/error paths.

## Risks

PF/VF valid and ack directions are easy to invert, which can break virtualization mailbox protocols. Atomic-request macro spelling is typo-preserving and should not be silently renamed without updating consumers. Error interrupts may require coordinated RAS handling outside NBIO.

## Test/Build Signals

Build signal: NBIO 7.4 interrupt handlers should compile with these macro names. Runtime signal: SR-IOV mailbox valid/ack events should move through the expected PF/VF path, and RAS or ATHUB error injection should report the matching source IDs.
