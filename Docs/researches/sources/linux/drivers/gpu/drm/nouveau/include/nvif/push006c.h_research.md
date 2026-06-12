# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/push006c.h

## Purpose
Defines class 006C-style push-buffer subchannel assignments and method/call/jump/data emission helpers.

## Important APIs/Data Structures
- Macro/register families: `PUSH006C_SUBC_NV06E`, `PUSH006C_SUBC_NV176E`, `PUSH006C_SUBC_NV826F`, `PUSH006C_SUBC_NV042`, `PUSH006C_SUBC_NV062`, `PUSH006C_SUBC_NV019`, `PUSH006C_SUBC_NV043`, `PUSH006C_SUBC_NV044`, `PUSH006C_SUBC_NV`, `PUSH006C_SUBC_NV05F`, `PUSH006C_SUBC_NV09F`, `PUSH006C_SUBC_NV04A`.
- Defines 23 non-guard macro entries in this header.

## Control Flow
Push-buffer construction first reserves space through `PUSH_WAIT`, emits class-specific headers and method data with `PUSH_*` macros, and submits pending words through `PUSH_KICK`. Debug builds also track segment boundaries and print each emitted word.

## Dependencies
- Direct includes: `nvif/push.h`, `nvhw/class/cl006c.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with `nvif/chan.h` channel push state and class headers under `nvhw/class`.
- Used by display/engine command submission code to pack methods, non-incrementing methods, calls, jumps, and raw data into push buffers.

## Risks
Push-buffer helpers depend on exact word counts, segment bounds, class header encodings, and method increments. Incorrect sizes or method ordering can corrupt the command stream and may only fail asynchronously on the GPU.

## Test/Build Signals
- Build signal: protected by an include guard.
- debug push builds (`CONFIG_NOUVEAU_DEBUG_PUSH` where present) add bounds checking and command tracing around emitted words.
