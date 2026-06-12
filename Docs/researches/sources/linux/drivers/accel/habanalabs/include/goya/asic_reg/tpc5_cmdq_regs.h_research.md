# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/tpc5_cmdq_regs.h

## Purpose
- Auto-generated register map for the `TPC5_CMDQ` command-queue block.
- Supplies the address constants needed to configure command completion handling and command-processor state for TPC5.

## Important APIs/Data Structures
- Exports 58 `#define mmTPC5_CMDQ_*` address macros.
- Global controls and diagnostics include `GLBL_CFG*`, protection, `GLBL_ERR_*`, security properties, and `GLBL_STS*`.
- Completion-queue controls include `CQ_CFG*`, `CQ_PTR_*`, `CQ_TSIZE`, `CQ_CTL`, `CQ_STS*`, rate-limit registers, `CQ_IFIFO_CNT`, and `CQ_BUF_*`.
- Command-processor support includes `CP_MSG_BASE0..3_ADDR_*`, `CP_LDMA_*_OFFSET`, `CP_LDMA_COMMIT_OFFSET`, `CP_FENCE*_RDATA`, `CP_FENCE*_CNT`, `CP_STS`, `CP_CURRENT_INST_*`, `CP_BARRIER_CFG`, and `CP_DBG_0`.
- Relative to the QM map for the same TPC, the absence of `PQ_*` confirms this is not the producer-facing submission queue.

## Control Flow
- The header is declarative only.
- Expected usage is to bind CQ buffers and CP message bases, let commands execute through the hardware command processor, then observe fences, current instruction, and completion state.
- Error-capture registers provide the failure-reporting side of that flow when access or protection problems occur.

## Dependencies
- Requires only macro expansion at compile time.
- Runtime callers need MMIO helpers, queue-buffer allocation, and CP command formatting logic defined outside this header.
- The block depends conceptually on the surrounding TPC5 config/QM machinery to provide meaningful commands to consume.

## Integration Points
- Integrates with TPC5 command-stream handling and fence-based synchronization.
- `GOYA_ASYNC_EVENT_ID_TPC5_CMDQ` in `goya_async_events.h` is the matching interrupt/fault identity for this block.
- The LDMA offset and message-base registers suggest interaction with shared descriptor memory managed according to device-level memory constants such as those in `goya.h`.

## Risks
- Confusing CMDQ and QM roles would leave software with partially initialized submission paths.
- CQ pointer or size mistakes can break completion handling even when command execution itself works.
- Security-property registers expose access-control behavior that higher-level code must respect.
- Because only addresses are defined here, the surrounding code bears all responsibility for correct bitfield programming and ordering.

## Test/Build Signals
- Build-time verification is limited to macro availability.
- Runtime verification should observe command progress, fence counts, completion queue activity, and error-reporting paths on hardware.
- Most regressions would present as integration failures rather than unit-test failures because the file itself contains no logic.
