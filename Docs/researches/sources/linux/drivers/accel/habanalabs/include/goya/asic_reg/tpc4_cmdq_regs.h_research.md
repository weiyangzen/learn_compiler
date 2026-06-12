# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_cmdq_regs.h

## Purpose
- Auto-generated MMIO register map for the `TPC4_CMDQ` block, labeled as prototype `CMDQ`.
- Describes the command-queue hardware used to feed command streams toward TPC4 and track command-processor progress.

## Important APIs/Data Structures
- Exported interface is 58 `#define mmTPC4_CMDQ_*` address macros.
- Global configuration/status registers: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_*`, `GLBL_SECURE_PROPS`, `GLBL_NON_SECURE_PROPS`, `GLBL_STS*`.
- Completion-queue bank: `CQ_CFG*`, `CQ_ARUSER`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, rate-limit controls, `CQ_IFIFO_CNT`, and `CQ_BUF_*`.
- Command-processor support: `CP_MSG_BASE0..3_ADDR_*`, `CP_LDMA_*_OFFSET`, `CP_LDMA_COMMIT_OFFSET`, fence read-data/counter registers, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, and `CP_DBG_0`.
- Compared with the QM map, this file does not expose a producer queue, which is consistent with a pure command-queue endpoint rather than a full queue manager.

## Control Flow
- No executable C logic exists here.
- The register layout suggests software configures the CQ buffer, message bases, and LDMA offsets, then observes CP and CQ status while commands are consumed.
- Fence and current-instruction registers provide the visible progress path after command submission, while error registers capture address/data context on failures.

## Dependencies
- Compile-time dependency is only on preprocessing.
- Runtime use depends on external MMIO helpers, descriptor formatting, and synchronization code.
- The command queue is conceptually downstream of dispatch logic that also knows the paired TPC4 config and queue-manager blocks.

## Integration Points
- Integrates with TPC4 command submission, especially firmware or driver code that packages command streams and fence semantics.
- `goya_async_events.h` defines `GOYA_ASYNC_EVENT_ID_TPC4_CMDQ`, which is the obvious interrupt/fault identity associated with this block.
- The CP message-base and LDMA offset registers imply communication with SRAM/host buffers whose sizes and placement are constrained by broader Goya constants such as those in `goya.h`.

## Risks
- Absence of producer-queue registers means callers must understand how this block is fed; confusing it with the QM block would lead to incomplete initialization.
- Misprogrammed CQ pointers, message bases, or LDMA offsets can corrupt completions or make the CP read the wrong command stream.
- Error/status registers capture raw address/data context only; without correct bitfield handling elsewhere, diagnostics can be misleading.
- Security-property registers indicate that privilege and access-mode bugs are possible even though the header itself is only an address map.

## Test/Build Signals
- Compile-time success verifies only that the command-queue macro names are available.
- Runtime smoke tests would need to submit commands, observe fence increments, and check CQ/CP status transitions on hardware.
- Since the file is pure constants, build failures surface as undefined identifiers, while behavioral failures surface only through MMIO integration tests or async-event/error reporting.
