# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/dma7_qm_regs.h

## Purpose
This auto-generated header defines the MMIO register map for the Gaudi `DMA7_QM` block, identified in the file banner as prototype `QMAN`. Its role is to give driver code stable symbolic names for queue-manager registers instead of hard-coding addresses. The register families show that this block covers queue provisioning, completion handling, command-processor messaging, arbitration, and error/status reporting for DMA queue management.

## Important APIs/Data Structures
The file exposes one data shape only: C preprocessor constants of the form `mmDMA7_QM_*`. There are 406 address macros spanning several functional groups:

- `GLBL_*`: global configuration, protection, secure/non-secure properties, status, interrupt/message enables, AXCACHE, error address/data, and memory-init busy state.
- `PQ_*`: producer queue base, size, producer/consumer indices, per-queue configuration, AXI user bits, and queue status.
- `CQ_*`: completion queue configuration, status, pointers, transfer size, control, and input FIFO counters.
- `CP_*`: command-processor message base addresses, LDMA offsets, fence readback, status, current instruction pointers, barrier configuration, debug, and write DMA transfer counters.
- `ARB_*`: arbitration configuration, choice weights, outstanding transaction limits, and master credit status.
- `CGM_*`, `LOCAL_RANGE_*`, `CSMR_*`, `HBW_RD_RATE_LIM_*`, `LBW_WR_RATE_LIM_*`, `IND_GW_APB_*`: clock-gating/status, local-range fencing, strict-priority tuning, bandwidth limiters, and indirect APB gateway access.

The include guard `ASIC_REG_DMA7_QM_REGS_H_` and the repeated “DO NOT EDIT” banner are also part of the interface contract: consumers should treat this as generated hardware description, not hand-maintained logic.

## Control Flow
There is no executable control flow in the header. The implied runtime flow comes from how a queue-manager block is typically programmed:

1. Global policy is established through `GLBL_*`, security-property, and rate-limit registers.
2. Producer queues are provisioned with `PQ_BASE_*`, `PQ_SIZE_*`, `PQ_CFG*`, then advanced through `PQ_PI_*` while hardware reports progress through `PQ_CI_*` and `PQ_STS*`.
3. Completion queues are configured through `CQ_CFG*`, pointer, size, and control registers, then monitored through `CQ_*_STS*` and FIFO counters.
4. The command processor uses `CP_MSG_BASE*`, LDMA offset, barrier, and fence registers to move or acknowledge work associated with queue execution.
5. Arbitration and bandwidth shaping are tuned with `ARB_*`, `HBW_RD_RATE_LIM_*`, `LBW_WR_RATE_LIM_*`, and strict-priority controls.
6. Fault handling and low-level serviceability use `GLBL_ERR_*`, `GLBL_MEM_INIT_BUSY`, and the indirect APB gateway registers.

## Dependencies
This header has no C-level dependencies beyond the preprocessor. It does not include other headers and defines no structs, enums, or inline helpers. Its practical dependency is on external driver code that can perform MMIO reads/writes using these addresses, plus hardware documentation that defines bitfields and required programming sequences. Those bitfields are not present here.

## Integration Points
Integration is by inclusion into Gaudi driver code that manages DMA queue-manager hardware. The register families indicate several specific integration surfaces:

- Queue submission code consumes `PQ_*` and `CQ_*` macros.
- Command-processor or microcode-facing code consumes `CP_*` registers.
- Performance and fairness tuning code consumes `ARB_*`, bandwidth limiters, and strict-priority controls.
- Security/isolation setup consumes `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, and `LOCAL_RANGE_*`.
- Diagnostics and bring-up paths consume `GLBL_STS*`, `GLBL_ERR_*`, `CGM_*`, and `IND_GW_APB_*`.

The address range is local to DMA engine 7’s queue manager, so code integrating this file must keep it paired with the DMA7 instance rather than assuming a shared queue-manager base.

## Risks
- The header is address-only. Any consumer that guesses bit meanings or sequencing from names alone risks subtle hardware misprogramming.
- Because it is auto-generated, manual edits would be overwritten or could desynchronize the software view from the RTL/database that produced it.
- Register families are heavily indexed (`_0`..`_4`, `_0`..`_31`), which increases the chance of off-by-one or wrong-queue selection bugs in call sites.
- Several names expose security, protection, and local-range controls; incorrect use could create isolation failures rather than simple functional bugs.
- Indirect gateway and error-reporting registers suggest service access paths that can be dangerous if used while the block is active.

## Test/Build Signals
Build signal is minimal but clear: this header should compile anywhere plain macro definitions are accepted. There is no executable code, so there are no unit-test hooks inside the file itself. Useful validation signals for downstream users would be:

- successful compilation of code that includes the header;
- absence of duplicate-symbol or malformed-macro issues;
- runtime MMIO smoke tests that verify queue setup, completion progress, arbitration behavior, and error reporting against the named register groups.

Within the header itself, the strongest quality signal is structural consistency: contiguous address progression, coherent register-family naming, and a complete include guard on an auto-generated register map.
