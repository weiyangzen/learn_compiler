# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/nvrm/gsp.h

## Purpose
Defines the central r535 GSP-RM ABI for static configuration, system info, ACPI data, firmware WPR/SR metadata, message queues, LibOS memory regions, interrupt tables, sequencer commands, and RPC message headers.

## Important APIs/data structures
Major structures include `GspStaticConfigInfo`, `GspSystemInfo`, ACPI method payloads, `GspFwWprMeta`, `GspFwSRMeta`, `GSP_ARGUMENTS_CACHED`, `MESSAGE_QUEUE_INIT_ARGUMENTS`, `GSP_MSG_QUEUE_ELEMENT`, `rpc_message_header_v03_00`, and sequencer command payloads.

## Control flow
The header is declarative, but it defines the payloads used in the boot flow: host provides system info and RM arguments, firmware returns static info, command/status queues carry RPCs/events, and suspend/resume metadata points firmware to saved WPR data.

## Dependencies
Depends on `nvrm/nvtypes.h` and includes `engine.h` for engine capability masks. Call sites depend on Linux ACPI, DMA, firmware, and Nouveau falcon/GSP infrastructure.

## Integration points
`gsp.c` uses nearly every major type here for static-info parsing, ACPI export, registry and system-info RPCs, LibOS setup, CPU sequencer execution, interrupt table retrieval, and suspend/resume setup. `rpc.c` mirrors the message header layout for queue transport.

## Risks
This is the highest-risk ABI header in the group: structure size, alignment, magic values, page size assumptions, and message queue offsets must match firmware exactly. Duplicate or stale definitions can cause silent boot or resume failures.

## Test/build signals
Build signal is successful compilation of GSP boot/RPC/FBSR paths. Runtime signals include firmware boot, `GSP_INIT_DONE`, valid static-info handles, working message queues, interrupt delivery, debug log population, and resume metadata accepted by firmware.
