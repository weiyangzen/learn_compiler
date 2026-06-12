# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc7_cmdq_regs.h

## Purpose
- Auto-generated register map for the `TPC7_CMDQ` command-queue block.
- Defines the completion-queue and command-processor MMIO addresses used when TPC7 consumes queued commands.

## Important APIs/Data Structures
- Exports 58 `#define mmTPC7_CMDQ_*` constants.
- Global registers expose configuration, protection, error capture, security properties, and status.
- The completion-queue bank includes configuration, pointer, size, control, status, rate-limit, FIFO count, and direct buffer readback registers.
- The command-processor bank includes message-base addresses, LDMA offsets, LDMA commit, fence read-data/counters, processor status, current instruction, barrier configuration, and debug state.
- No producer-queue registers are present, which keeps this block scoped to command consumption and completion tracking.

## Control Flow
- There is no C logic in the file.
- The expected runtime pattern is CQ/CP setup, command execution by the internal processor, then polling or interrupt-driven observation of fences, current instruction, and completion state.
- Error address/data capture registers provide failure context when the command queue hits access or protection faults.

## Dependencies
- Compile-time dependency is only on preprocessor inclusion.
- Runtime users need MMIO primitives and external command formatting/submission logic.
- This block works in concert with the TPC7 queue manager and TPC7 config block rather than independently.

## Integration Points
- Integrates with TPC7 command-stream handling and fence synchronization.
- `GOYA_ASYNC_EVENT_ID_TPC7_CMDQ` in `goya_async_events.h` is the matching async identity for this block.
- LDMA/message-base controls imply shared-memory interaction constrained by broader device memory layout constants such as those in `goya.h`.

## Risks
- Treating CMDQ like a full queue-manager endpoint would leave submission incomplete.
- CQ pointer/size errors can break completion semantics even if execution proceeds internally.
- Security-property and protection registers make permission handling part of correct initialization.
- Since bitfields are absent, callers must coordinate multiple external definitions correctly.

## Test/Build Signals
- Build-time signal is the presence of the macros.
- Runtime validation should check command consumption, fence increments, completion visibility, and fault capture on hardware.
- Failures are likely to show up only in integration or device tests, because the header itself contains no logic.
