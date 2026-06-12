# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/push.h

## Purpose
Defines the generic NVIF push-buffer state, wait/kick helpers, data emission macros, method packing helpers, and DRF-backed method-field helpers.

## Important APIs/Data Structures
- Structs: `nvif_push`, `nvif_mem`.
- Callback members: `wait` and `kick` in `struct nvif_push`.
- Inline helpers: `PUSH_WAIT` and `PUSH_KICK`.
- Macro/register families: `PUSH_DATA`, `PUSH_RSVD`, `PUSH_MTHD`, `PUSH_NINC`, `PUSH_IMMD`, `PUSH_WAIT`, `PUSH_KICK`, and generated `PUSH_*` packing helpers.
- Defines 55 non-guard macro entries in this header.

## Control Flow
Push-buffer construction first reserves space through `PUSH_WAIT`, emits class-specific headers and method data with `PUSH_*` macros, and submits pending words through `PUSH_KICK`. Debug builds also track segment boundaries and print each emitted word.

## Dependencies
- Direct includes: `nvif/mem.h`, `nvif/printf.h`, `nvhw/drf.h`.
- Depends on NVIF memory objects for the mapped push buffer, NVIF logging helpers for debug tracing, and DRF helpers for packing method fields.

## Integration Points
- Integrated with `nvif/chan.h` channel push state and class headers under `nvhw/class`.
- Used by display/engine command submission code to pack methods, non-incrementing methods, calls, jumps, immediate data, and raw data into push buffers.
- Class-specific push headers such as `push006c.h`, `push906f.h`, `pushc37b.h`, and `pushc97b.h` provide packet header formats on top of this generic layer.

## Risks
Push-buffer helpers depend on exact word counts, segment bounds, class header encodings, and method increments. Incorrect sizes or method ordering can corrupt the command stream and may only fail asynchronously on the GPU.

## Test/Build Signals
- Build signal: protected by an include guard.
- Contains compile-time assertions or assertion macros.
- Configuration-sensitive paths: `CONFIG_NOUVEAU_DEBUG_PUSH`.
- Debug push builds add bounds checking and command tracing around emitted words.
