# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvhw/ref/gh100/dev_fsp_pri.h

## Purpose
Defines GH100 FSP private-register base and queue/message-queue head and tail register arrays.

## Important APIs/Data Structures
- Macro/register families: `NV_PFSP_MSGQ_HEAD`, `NV_PFSP_MSGQ_TAIL`, `NV_PFSP_QUEUE_HEAD`, `NV_PFSP_QUEUE_TAIL`.
- Defines 16 non-guard macro entries in this header.

## Control Flow
FSP communication code advances queue and message-queue head/tail pointers through indexed register offsets, using the declared array sizes and value fields to synchronize producer/consumer state with firmware.

## Dependencies
- No direct includes.
- Intended to be included beside Nouveau register/push helpers such as `nvhw/drf.h` or class-specific push-buffer code that understands `lo:hi` field macros.

## Integration Points
- Integrated with GPU-family-specific initialization, firmware, memory-management, or engine code that targets `gh100` registers.
- Register/field families present: `NV_PFSP_MSGQ_HEAD`, `NV_PFSP_MSGQ_TAIL`, `NV_PFSP_QUEUE_HEAD`, `NV_PFSP_QUEUE_TAIL`.
- Consumers typically combine these definitions with `nvhw/drf.h` and `nvkm_rd32`/`nvkm_wr32` accessors.

## Risks
Queue head/tail offsets are protocol-critical. Off-by-one queue indices or stale pointer values can wedge FSP command or response processing.

## Test/Build Signals
- Build signal: protected by an include guard.
- no standalone tests in the header; validation comes from successful Nouveau builds and hardware paths that exercise the generated register/class constants.
