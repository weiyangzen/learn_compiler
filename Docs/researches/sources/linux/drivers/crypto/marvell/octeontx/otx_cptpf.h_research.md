# Research: sources/linux/drivers/crypto/marvell/octeontx/otx_cptpf.h

## Purpose
Defines the PF-private device container and the small exported PF-side interfaces that other OcteonTX CPT PF source files use.

## Important APIs/Data Structures
- `struct otx_cpt_device` stores PF MMIO base, PCI handle, engine-group state, PF type, and SR-IOV VF counts.
- `otx_cpt_mbox_intr_handler()` is exported for the PF main interrupt stub to call.
- `otx_cpt_disable_all_cores()` is exported from the microcode/engine-group side for PF initialization and teardown.

## Control Flow
- `otx_cptpf_main.c` allocates and fills `struct otx_cpt_device`.
- `otx_cptpf_mbox.c` consumes the same object to interpret mailbox messages and program queue state.
- `otx_cptpf_ucode.c` uses the embedded `eng_grps` state and exported helper declarations to manage engine groups and core enablement.

## Dependencies
- Includes `otx_cptpf_ucode.h`, so PF device state is tightly coupled to the engine-group manager.
- Depends on kernel PCI/device infrastructure.

## Integration Points
- This header is the PF-side shared state boundary between probe logic, mailbox control logic, and microcode/engine-group management.

## Risks
- `struct otx_cpt_device` is shared mutable state across several files; field meaning must stay consistent.
- The header is intentionally small, so hidden coupling to included engine-group structures is strong.

## Test/Build Signals
- Build signal: PF source files all include this header, so structure drift causes immediate compile failures.
- Runtime signals include correct PF type detection, VF count tracking, and mailbox/engine-group interactions working through the shared device object.
