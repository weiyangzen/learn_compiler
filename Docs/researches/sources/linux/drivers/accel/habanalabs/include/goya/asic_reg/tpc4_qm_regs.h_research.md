# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc4_qm_regs.h

## Purpose
- Auto-generated MMIO register map for the Goya `TPC4_QM` queue-manager block.
- Defines how software programs producer/completion queues and command-processor support for TPC4 work submission.

## Important APIs/Data Structures
- The file exports 78 `#define mmTPC4_QM_*` address macros.
- Global policy/status registers: `GLBL_CFG*`, protection, error capture, secure/non-secure properties, and `GLBL_STS*`.
- Producer-queue interface: `PQ_BASE_*`, `PQ_SIZE`, `PQ_PI`, `PQ_CI`, `PQ_CFG*`, `PQ_PUSH0..3`, `PQ_STS*`, read-rate limiting, and `PQ_BUF_*`.
- Completion-queue interface: `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, read-rate limiting, `CQ_IFIFO_CNT`, and `CQ_BUF_*`.
- Command-processor support mirrors the command-queue block: `CP_MSG_BASE*`, `CP_LDMA_*_OFFSET`, `CP_LDMA_COMMIT_OFFSET`, fences, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, `CP_DBG_0`.

## Control Flow
- The header has no algorithms, but the exposed register groups define the operational sequence.
- Software allocates queue memory, programs base/size/configuration, pushes producer entries, and tracks retirement through CQ state and CP fence counters.
- Buffer readback windows and `*_STS*` registers support debugging or polling without direct host-side interpretation of opaque queue memory.

## Dependencies
- Only preprocessor inclusion is required at build time.
- Runtime callers need MMIO helpers plus field definitions sourced elsewhere.
- `goya.h` provides relevant device-level constants such as `QMAN_PQ_ENTRY_SIZE` and TPC topology that help consumers size and index queue resources.

## Integration Points
- Integrates with TPC4 dispatch and queue scheduling, alongside `tpc4_cfg_regs.h` for actual execution state and `tpc4_cmdq_regs.h` for command-stream consumption.
- The block name matches `GOYA_ASYNC_EVENT_ID_TPC4_QM` in `goya_async_events.h`, tying queue faults or interrupts to this register bank.
- CP message/LDMA registers imply interaction with host/SRAM-resident descriptors and synchronization messages managed at the device level.

## Risks
- Queue-manager setup bugs often manifest as hangs or lost completions, not as obvious immediate failures.
- Producer and completion queues each have independent pointer/state registers; mismatching them can silently desynchronize host and device views.
- Security-property and protection registers make this part of the trust boundary for submitted work.
- As an auto-generated file with no bitfields, it is easy for surrounding code to use correct addresses but incorrect masks or ordering.

## Test/Build Signals
- Build signal is limited to successful inclusion and symbol resolution.
- Runtime validation should cover queue submission, completion consumption, fence behavior, error capture, and async-event delivery.
- Useful smoke coverage would include both happy-path dispatch and forced error scenarios that populate `GLBL_ERR_*`.
