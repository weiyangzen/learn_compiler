# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_cmdq_masks.h

## Purpose
This auto-generated header defines the bit positions and masks for the Goya `TPC0_CMDQ` block. It is the semantic layer for programming the TPC0 command queue MMIO registers: global enables and stop/flush controls, error reporting, secure properties, completion queue state, and the command-processor sideband controls.

## Important APIs/Data Structures
The usable interface is the macro set itself. The highest-value groups are `TPC0_CMDQ_GLBL_CFG0_*` and `TPC0_CMDQ_GLBL_CFG1_*` for enabling and stopping the PQF/CQF/CP/DMA sub-engines; `TPC0_CMDQ_GLBL_ERR_CFG_*`, `TPC0_CMDQ_GLBL_STS0_*`, and `TPC0_CMDQ_GLBL_STS1_*` for fault handling; `TPC0_CMDQ_GLBL_SECURE_PROPS_*` and `TPC0_CMDQ_GLBL_NON_SECURE_PROPS_*` for ASID/MMBP tagging; `TPC0_CMDQ_CQ_*` fields for completion queue pointer, size, credits, inflight count, and rate limiting; and `TPC0_CMDQ_CP_*` fields for message bases, LDMA offsets, fence counters, current instruction reporting, barrier configuration, and debug status.

## Control Flow
There is no executable logic here, but the field groups imply the programming sequence. Software enables queue sub-blocks through `GLBL_CFG0`, optionally asserts stop or flush bits through `GLBL_CFG1`, programs completion queue geometry and rate limits through the `CQ_*` fields, points the CP message and LDMA offsets at host-visible memory, then polls `GLBL_STS*`, `CQ_STS*`, and `CP_STS` to determine whether work drained, faulted, or stalled. Error recovery also flows through these fields because the same header exposes stop-on-error, interrupt enable, and captured fault-address data layout.

## Dependencies
This file depends on the companion address map in `tpc0_cmdq_regs.h`; without that file these masks have no register locations to apply to. It also assumes the surrounding driver provides MMIO read/write helpers and standard bitfield composition logic. The naming makes clear that it is generated from a hardware register database rather than handwritten driver code.

## Integration Points
The macros are the contract between low-level HabanaLabs queue-management code and the TPC0 CMDQ hardware instance. The secure property fields connect to whatever address-space tagging and memory-bypass policy the driver applies, the CQ fields connect to host memory used for completion tracking, and the CP/LDMA/fence fields connect to command sequencing, synchronization objects, and data movement infrastructure around a TPC launch.

## Risks
The risk surface is high because every field directly controls hardware behavior. A wrong shift or mask in queue-credit, stop/flush, or LDMA-related fields would corrupt queue state or DMA programming. The header is also easy to misuse because several field groups are structurally similar, so mixing up `CQ_CTL` and `CQ_CTL_STS` or the various fence counters is plausible. Since it is auto-generated, any drift from the actual RTL database would propagate into all consumers silently.

## Test/Build Signals
This header contributes compile-time constants only, so build coverage is limited to successful inclusion and macro expansion. The strongest local correctness signals are the consistent `*_SHIFT`/`*_MASK` pairing, full-width masks for raw address/data capture registers, and the one-to-one coverage of the register families named in the companion `tpc0_cmdq_regs.h` address map.
