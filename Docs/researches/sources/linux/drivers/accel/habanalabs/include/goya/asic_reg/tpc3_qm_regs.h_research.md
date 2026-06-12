# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_qm_regs.h

## Purpose
- Auto-generated MMIO register map for the Goya `TPC3_QM` block, labeled as prototype `QMAN`.
- Exposes the queue-manager address layout used to submit work to TPC3, track queue progress, and inspect command-processor state.

## Important APIs/Data Structures
- `#define mmTPC3_QM_*` macros are the only exported interface; there are 78 register-address constants.
- Global control/status registers: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_*`, `GLBL_SECURE_PROPS`, `GLBL_NON_SECURE_PROPS`, `GLBL_STS*`.
- Producer-queue registers: `PQ_BASE_*`, `PQ_SIZE`, `PQ_PI`, `PQ_CI`, `PQ_CFG*`, `PQ_PUSH*`, `PQ_STS*`, rate-limit registers, and `PQ_BUF_*`.
- Completion-queue registers: `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, rate-limit registers, `CQ_IFIFO_CNT`, and `CQ_BUF_*`.
- Command-processor registers: `CP_MSG_BASE*`, `CP_LDMA_*_OFFSET`, `CP_FENCE*_RDATA`, `CP_FENCE*_CNT`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`.

## Control Flow
- This header contains no executable logic; control flow is imposed by the driver that programs these addresses.
- The visible programming sequence is: configure global policy, provision producer/completion queue memory, advance PI/CI, let the CP issue LDMA/fence operations, then read queue and CP status back through `*_STS*` and buffer windows.
- Presence of both producer and completion queue banks shows bidirectional flow: host submission enters through `PQ_*`, completion/retirement is observed through `CQ_*`.

## Dependencies
- Depends only on the C preprocessor and include guards at compile time.
- Runtime use depends on external MMIO read/write helpers and memory allocation for PQ/CQ buffers; those helpers are not defined here.
- The queue entry size and TPC topology constants in `goya.h` are relevant companion definitions for consumers of this map.

## Integration Points
- Integrates with Goya TPC work-submission code that needs the TPC3 queue-manager base addresses.
- Naming aligns with `GOYA_ASYNC_EVENT_ID_TPC3_QM` in `goya_async_events.h`, which is the obvious event-side companion for this hardware block.
- The command-processor message-base and LDMA offset registers suggest tight coupling to descriptor/messaging code that prepares queue payloads in SRAM or host-visible memory.

## Risks
- This file is auto-generated; any manual consumer assumptions about field meaning must stay synchronized with the generating hardware spec.
- Wrong queue base, size, or PI/CI programming would misroute work or deadlock queue progress.
- Secure/non-secure property registers indicate privilege-sensitive behavior; misuse could become an isolation bug rather than a simple functional defect.
- Register names expose addresses only, not bitfields, so callers must source field encodings elsewhere and can easily combine the wrong constants.

## Test/Build Signals
- Build signal is mainly compile-time: successful inclusion proves the macro names exist and the include guard is intact.
- There is no unit-test logic here; meaningful validation is hardware-facing and would involve queue submission, fence completion, and async-event/error-path observation.
- Because the file is pure macros, regressions are most likely to surface as broken MMIO accesses, mismatched offsets, or unresolved identifiers during driver builds.
