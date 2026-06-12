# Research: sources/linux/sound/soc/qcom/qdsp6/q6prm.c

## Purpose

`q6prm.c` implements the Qualcomm Q6 Proxy Resource Manager GPR service. It sends synchronous AudioReach commands to request or release LPASS hardware resources and audio clocks, then exposes those operations to child clock/resource providers.

## Important APIs/Data Structures

- `struct q6prm` stores the GPR device, wait queue, response result, device pointer, and command mutex.
- `q6prm_set_lpass_clock()` requests a clock when `freq` is nonzero and releases it when `freq` is zero.
- `q6prm_vote_lpass_core_hw()` and `q6prm_unvote_lpass_core_hw()` request and release LPASS/DCODEC hardware-core resources.
- `struct prm_cmd_request_hw_core`, `struct prm_cmd_request_rsc`, and `struct prm_cmd_release_rsc` are packed PRM command payloads.

## Control Flow

Probe allocates `struct q6prm`, initializes locking and waitqueue state, checks ADSP readiness via `q6apm_is_adsp_ready()`, and populates OF child devices. Callers build a GPR packet with `audioreach_alloc_cmd_pkt()`, fill the PRM parameter block, and wait through `audioreach_send_cmd_sync()`. `prm_callback()` records request/release response status and wakes the waiter.

## Dependencies

The driver depends on GPR/APR infrastructure, AudioReach packet helpers, Q6APM readiness, PRM module constants from Qualcomm DT bindings, and child OF devices such as the Q6PRM clock provider.

## Integration Points

`q6prm-clocks.c` calls the exported clock and resource vote APIs. Machine and backend drivers indirectly rely on them when enabling MI2S, codec macro, or LPASS core clocks.

## Risks

The code retrieves PRM state from `dev->parent`, so child-device topology must be correct. Synchronous command waits rely on matching response opcodes; dropped or unexpected DSP replies surface as clock enable failures. The exported vote API ignores client handles, so it is not a reference-counting client-handle implementation.

## Test/Build Signals

Build signals include successful linkage of exported Q6PRM symbols. Runtime signals are `qcom,q6prm` probe, child device population, and successful `PRM_CMD_RSP_REQUEST_HW_RSC` or `PRM_CMD_RSP_RELEASE_HW_RSC` responses during audio clock operations.
