# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_qm_regs.h

## Purpose
- Auto-generated queue-manager register map for `TPC5_QM`.
- Defines the MMIO addresses used to submit work to TPC5, observe completions, and inspect command-processor state associated with that queue manager.

## Important APIs/Data Structures
- Exports 78 `#define mmTPC5_QM_*` constants.
- Global controls include configuration, protection, error capture, secure/non-secure properties, and status.
- Producer queue registers cover base, size, producer/consumer indices, queue configuration, push ports, status, rate limiting, and direct buffer readback.
- Completion queue registers cover pointer, size, control, status, rate limiting, FIFO count, and direct buffer readback.
- Command-processor support mirrors other QMAN blocks with message-base, LDMA offset, fence, current-instruction, barrier, and debug registers.

## Control Flow
- No code executes in this header.
- Visible queue flow is: initialize PQ/CQ memory, publish work through `PQ_PUSH*` and PI updates, then retire/inspect work through CQ and CP status/fence registers.
- Presence of both producer and completion queues shows this block is the software-visible handshake point between host submission and TPC5 execution.

## Dependencies
- Compile-time dependency is just on inclusion.
- Runtime dependency is on MMIO accessors and descriptor-encoding logic defined elsewhere.
- `goya.h` is a natural companion because `QMAN_PQ_ENTRY_SIZE` and `TPC_MAX_NUM` influence how users reason about queue layout and per-TPC indexing.

## Integration Points
- Integrates with TPC5 dispatch and with `tpc5_cfg_regs.h` for the actual execution state consumed by submitted work.
- `goya_async_events.h` provides the matching `GOYA_ASYNC_EVENT_ID_TPC5_QM` identifier for block-level fault or interrupt reporting.
- The CP message-base and LDMA registers imply that queue-managed descriptors live in shared memory regions under broader Goya memory-map rules.

## Risks
- Producer/completion queue desynchronization is a primary functional risk.
- Protection and secure-property controls mean misuse can affect isolation, not just correctness.
- CP offset registers are low-level and could redirect internal DMA activity if programmed incorrectly.
- Auto-generated files can change wholesale between hardware revisions, so hard-coded assumptions in wrappers are brittle.

## Test/Build Signals
- Compile-time signal is the presence of the macro names.
- Hardware-facing validation should cover PQ submission, CQ draining, CP fence progress, and error-path collection.
- Failures from this header are usually MMIO offset mismatches or sequencing bugs observed during queue integration tests.
