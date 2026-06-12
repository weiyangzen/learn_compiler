# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc6_cmdq_regs.h

## Purpose
- Auto-generated register map for the `TPC6_CMDQ` command-queue block.
- Exposes the completion-queue and command-processor MMIO layout used when TPC6 consumes queued commands.

## Important APIs/Data Structures
- Exports 58 `#define mmTPC6_CMDQ_*` address macros.
- Global registers provide configuration, protection, error capture, security properties, and status.
- Completion-queue registers cover configuration, ARUSER tagging, pointer/size/control, status, rate limiting, FIFO count, and buffer readback.
- Command-processor registers expose message-base addresses, LDMA offsets and commit control, four fence data/counter pairs, processor status, current instruction, barrier configuration, and one debug register.
- There is no `PQ_*` family here, distinguishing CMDQ from the full queue-manager block.

## Control Flow
- The header is declarative only.
- Software programs CQ/CP state, then the hardware command processor advances through queued instructions while fences and status registers provide visibility.
- Error registers preserve failing address/data context when the command queue hits access or protection issues.

## Dependencies
- Depends only on macro inclusion at compile time.
- Runtime users need MMIO support, queue memory management, and command formatting code outside this file.
- The command queue is part of the broader TPC6 submission pipeline together with the QM and CFG blocks.

## Integration Points
- Integrates with TPC6 command submission and fence-based synchronization logic.
- `GOYA_ASYNC_EVENT_ID_TPC6_CMDQ` in `goya_async_events.h` is the matching block-level async signal.
- LDMA and message-base registers imply shared-memory interaction governed by broader Goya address-space constants such as those in `goya.h`.

## Risks
- CQ-only initialization is easy to misuse if surrounding code assumes this block accepts producer submissions directly.
- Fence and current-instruction state are useful but low-level; misinterpretation can hide the real source of queue stalls.
- Security properties and protection registers can create privilege faults that look like functional command failures.
- With address-only macros, all field semantics must be kept consistent externally.

## Test/Build Signals
- Successful compile proves the macro names are present.
- Runtime testing should exercise command consumption, fence advancement, CQ state changes, and error capture on hardware.
- Behavioral regressions will primarily appear in integration tests or async fault handling, not as logic failures inside this file.
