# Research: sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.h

## Purpose
This header defines the AI MxGPU mailbox protocol constants, request/event IDs, exported virtualization operations, IRQ helper prototypes, and byte offsets for mailbox control bits.

## Important APIs/Data Structures
Timeout constants cover ACK polling, message polling, FLR polling, and reset-request retry count. `enum idh_request` defines VF-to-PF requests for init/fini/reset GPU access, init data, error logging, ready-to-reset, RAS poison, and bad-page requests. `enum idh_event` defines PF-to-VF events including ready, FLR notification/completion, query alive, init data ready, RAS poison/error/bad-page notifications, unrecoverable error, and text messages. The header exports `xgpu_ai_virt_ops` and mailbox IRQ helper prototypes.

## Control Flow
There is no executable control flow in the header. The macros `AI_MAIBOX_CONTROL_TRN_OFFSET_BYTE` and `AI_MAIBOX_CONTROL_RCV_OFFSET_BYTE` compute byte offsets into `mmBIF_BX_PF0_MAILBOX_CONTROL`, used by the C file to set transmit valid and receive ACK bits.

## Dependencies
The control-offset macros depend on `SOC15_REG_OFFSET`, `NBIO`, and `mmBIF_BX_PF0_MAILBOX_CONTROL` being visible from included NBIO/SOC15 headers in the consumer. Function prototypes depend on `struct amdgpu_device` and `struct amdgpu_virt_ops`.

## Integration Points
`mxgpu_ai.c` implements the protocol declared here. AMDGPU SR-IOV setup code uses the exported `xgpu_ai_virt_ops` and IRQ helper prototypes to bind AI virtual GPU behavior.

## Risks
The macro name uses `MAIBOX` rather than `MAILBOX`; consumers must use the exact existing spelling. Request/event numeric values are firmware/host protocol ABI and must not be changed casually. Timeout tuning affects reset and PF communication behavior.

## Test/Build Signals
Successful compilation of `mxgpu_ai.c` and SR-IOV setup users validates declarations and macros. Runtime signals include recognized request/event IDs in PF/VF mailbox exchange and correct byte-level control of transmit valid and receive ACK bits.
