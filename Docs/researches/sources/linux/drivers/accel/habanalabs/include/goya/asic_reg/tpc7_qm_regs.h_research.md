# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_qm_regs.h

## Purpose
- Auto-generated queue-manager register map for `TPC7_QM`.
- Defines the producer/completion queue and command-processor address layout used for TPC7 work submission.

## Important APIs/Data Structures
- Exports 78 `#define mmTPC7_QM_*` macros.
- Global registers provide configuration, protection, error capture, secure/non-secure properties, and status.
- Producer queue registers cover base, size, PI/CI, configuration, push ports, status, rate limiting, and buffer readback.
- Completion queue registers cover configuration, pointer, size, control, status, rate limiting, FIFO count, and buffer readback.
- Command-processor registers cover message bases, LDMA offsets and commit, fences, processor status, current instruction, barrier configuration, and debug state.

## Control Flow
- The header carries no procedural code.
- Software-visible flow is queue initialization, producer submission through `PQ_PUSH*`/PI updates, then completion observation through CQ and CP registers.
- Buffer windows and status groups support polling and diagnosis without requiring direct parsing of queue memory elsewhere.

## Dependencies
- Compile-time dependency is only on inclusion.
- Runtime users require MMIO accessors, queue descriptor semantics, and memory management defined outside this file.
- `goya.h` is a companion for queue entry sizing and device-level TPC inventory.

## Integration Points
- Integrates with TPC7 dispatch and with `tpc7_cfg_regs.h` plus `tpc7_cmdq_regs.h`.
- `GOYA_ASYNC_EVENT_ID_TPC7_QM` in `goya_async_events.h` is the matching async identity for this block.
- CP message-base and LDMA programming imply shared descriptor memory coordinated across the Goya address map.

## Risks
- Incorrect PQ/CQ setup can deadlock or lose completions silently.
- Protection and security-property programming is part of the dispatch trust boundary.
- Queue-manager assumptions copied from another TPC instance are likely valid structurally here, but still risky if software hard-codes base-address arithmetic instead of using the macros.
- Address-only exports leave bitfield correctness and sequencing entirely to surrounding code.

## Test/Build Signals
- Build-time signal is only that the macros resolve.
- Runtime smoke tests should cover producer submissions, completion draining, CP fence updates, and error capture on TPC7.
- Integration regressions would likely appear as queue stalls or wrong MMIO accesses rather than as failures in this header itself.
