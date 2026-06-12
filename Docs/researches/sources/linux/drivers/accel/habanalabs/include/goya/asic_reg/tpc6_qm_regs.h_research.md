# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_qm_regs.h

## Purpose
- Auto-generated queue-manager register map for `TPC6_QM`.
- Supplies the address constants needed for producer/completion queue control and command-processor coordination for TPC6 submissions.

## Important APIs/Data Structures
- Exports 78 `#define mmTPC6_QM_*` macros.
- Global block registers provide configuration, protection, error capture, security properties, and status.
- `PQ_*` registers describe producer-queue base, size, PI/CI, configuration, push ports, status, rate limiting, and buffer readback.
- `CQ_*` registers describe completion-queue configuration, pointers, control, status, rate limiting, FIFO count, and buffer readback.
- `CP_*` registers describe message bases, LDMA offsets, commit, fences, processor status, current instruction, barrier configuration, and debug state.

## Control Flow
- There is no C control flow in the header.
- The inferred queue flow is initialization of PQ/CQ resources, producer writes through `PQ_PUSH*` and PI updates, then completion tracking through CQ and CP state.
- The direct buffer windows indicate this block can expose queue contents or snapshots for debug/polling purposes.

## Dependencies
- Compile-time dependency is only on the preprocessor.
- Runtime use depends on MMIO accessors plus queue descriptor semantics defined elsewhere.
- `goya.h` is a companion for queue entry sizing and device-wide TPC-count expectations.

## Integration Points
- Integrates with TPC6 work submission and with `tpc6_cfg_regs.h` for the execution state that queued work eventually drives.
- The matching async-event identity is `GOYA_ASYNC_EVENT_ID_TPC6_QM` in `goya_async_events.h`.
- CP message-base and LDMA programming imply interaction with host/SRAM buffers coordinated at the device level.

## Risks
- PQ/CQ state bugs can silently desynchronize software and hardware progress.
- Protection and security-property registers are part of the submission trust boundary.
- Wrong LDMA offsets or message bases could redirect internal fetches to incorrect memory regions.
- Auto-generated address maps are revision-sensitive; surrounding abstractions should avoid duplicating the constants.

## Test/Build Signals
- Compile-time signal is limited to macro resolution.
- Runtime coverage should include producer submission, completion draining, fence progress, and explicit error-path checks.
- Likely failure modes are MMIO programming mistakes observed under queue integration rather than source-only test failures.
