# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_qm_arc_acp_eng_regs.h

## Purpose
This header maps the ARC ACP engine register file associated with the MME queue manager. It is a large, auto-generated register bank for ACP programming and status exchange rather than an algorithm-specific descriptor.

## Important APIs/Data Structures
The file exposes 272 register addresses spanning 0x40CF000 through 0x40CF43C. The visible pattern starts with dense `ACP_PI_REG_<n>` slots and continues through additional ACP engine windows in the same contiguous region, indicating mailbox-style or producer-interface arrays rather than bespoke per-register semantics.

## Control Flow
There is no control flow in the header. The implied runtime flow is firmware or driver code pushing ACP interface values into these indexed registers, then the ARC-related logic consuming them as part of queue-manager execution.

## Dependencies
No include dependencies exist. The meaningful dependency is on the ARC/QM complex described by the other listed QM headers, especially the AUX and top-level QMAN register maps that would sequence or observe this engine.

## Integration Points
It integrates with `dcore0_mme_qm_arc_aux_regs.h`, `dcore0_mme_qm_regs.h`, and the duplication engine headers as part of the broader QM ARC subsystem.

## Risks
The major risk is poor semantic discoverability: a huge indexed bank with little per-register naming makes accidental index misuse likely. Firmware and driver code must also agree on register slot conventions, or the interface will break silently.

## Test/Build Signals
Useful signals are firmware bring-up logs, queue-manager ARC handshake tests, and register-window read/write sweeps across the contiguous ACP range. Build-only coverage is weak because the file is just an address list.

