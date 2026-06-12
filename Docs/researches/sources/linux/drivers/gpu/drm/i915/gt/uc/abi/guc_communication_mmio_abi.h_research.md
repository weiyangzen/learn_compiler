# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/abi/guc_communication_mmio_abi.h

## Purpose
This header documents GuC MMIO-based communication through software scratch registers, primarily for early initialization and CTB setup.

## Important APIs/Data Structures
The main exported constant is `GUC_MAX_MMIO_MSG_LEN`, set to 4 dwords. The documented message format embeds HXG messages directly in scratch registers.

## Control Flow
There is no executable flow. Runtime code writes request dwords into scratch registers, triggers the GuC interrupt, and polls the first register for a GuC-origin response.

## Dependencies
It depends conceptually on the HXG message ABI and platform scratch-register availability, though it does not include other headers directly.

## Integration Points
`intel_guc_send_mmio()` uses this ABI to send self-config and early control requests before CTB communication is active.

## Risks
MMIO message length is limited, so actions needing larger payloads must use CTB/shared memory. Register selection differs between Gen9 and Gen11+, making send-register initialization critical.

## Test/Build Signals
Build signal is use of `GUC_MAX_MMIO_MSG_LEN` by GuC initialization code. Runtime signal is successful early MMIO command completion without timeout, retry exhaustion, or protocol error.
