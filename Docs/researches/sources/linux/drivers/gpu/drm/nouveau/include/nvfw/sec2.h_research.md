# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvfw/sec2.h

## Purpose
- Defines SEC2 firmware arguments, initialization messages, and ACR bootstrap command/message layouts.
- Covers both original and v1/v2 unit/command variants used by different firmware generations.

## Important APIs/Data Structures
- `struct nv_sec2_args` carries frequency, falcon trace buffer location, DMA index, and secure-mode flag.
- `struct nv_sec2_init_msg` and `nv_sec2_init_msg_v1` describe command/message queues and software-managed memory.
- `struct nv_sec2_acr_bootstrap_falcon_cmd`/`msg` and v1 variants encode reset flags, falcon id, error code, and unknown generation-specific fields.
- Unit constants identify INIT, UNLOAD, and ACR units for v1 and v2 numbering.

## Control Flow
- This file only defines firmware message layouts.
- Host SEC2 code exchanges init messages to discover queues, then sends ACR bootstrap commands and decodes returned status/error fields.

## Dependencies
- Depends on common `nvfw_falcon_cmd` and `nvfw_falcon_msg` structures defined elsewhere in the firmware layer.
- Consumers provide fixed-width integer and boolean type definitions.

## Integration Points
- Integrates SEC2 firmware with secure falcon bootstrap flows, especially where SEC2 rather than PMU owns ACR operations.
- Queue IDs map firmware queue records to host command and message queues.

## Risks
- ABI layout is fragile, especially v1 structures with unknown fields that must be preserved.
- Unit number differences between versions can route messages to the wrong firmware handler if selected incorrectly.
- Error code interpretation depends on firmware conventions not encoded in this header.

## Test/Build Signals
- Build success validates structure visibility to SEC2/ACR code.
- Runtime signals include SEC2 init queue discovery, ACR bootstrap replies, and correct behavior across v1/v2 unit numbering.
