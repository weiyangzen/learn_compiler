# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cpt_common.h

## Purpose
Defines the small shared contract between OcteonTX CPT PF and VF code. It standardizes PF/VF type IDs, mailbox opcodes, and the fixed mailbox payload format used across the rest of the driver.

## Important APIs/Data Structures
- `enum otx_cptpf_type` identifies PF personality as AE or SE.
- `enum otx_cptvf_type` identifies VF engine type expectations.
- `enum otx_cpt_mbox_opcode` defines the PF/VF mailbox protocol: `VF_UP`, `VF_DOWN`, `READY`, queue length setup, engine-group binding, priority setup, PF type query, and ACK/NACK.
- `struct otx_cpt_mbox` is the two-word mailbox payload shared by PF and VF code.

## Control Flow
- This header does not execute logic directly.
- Its enums drive switch statements in `otx_cptpf_mbox.c` and `otx_cptvf_mbox.c`.
- The PF/VF type enums also inform probe-time setup and crypto-engine selection in PF/VF main and algorithm code.

## Dependencies
- Includes only basic kernel type and device headers.
- Is included by PF management, VF management, mailbox, and algorithm sources.

## Integration Points
- Serves as the protocol boundary between SR-IOV PF control code and VF runtime code.
- Provides a stable format for programming mailbox MMIO windows described in `otx_cpt_hw_types.h`.

## Risks
- Because the mailbox format is tiny and raw, any opcode mismatch between PF and VF implementations would break bring-up.
- Enum semantics are overloaded into multiple subsystems, so changes here propagate broadly.

## Test/Build Signals
- Build signal: many OcteonTX driver files include this header, so incompatible edits cause immediate compile fallout.
- Runtime signals are mailbox-driven: successful VF ready/queue/group negotiation depends on this contract matching on both sides.
