# Research: sources/linux/drivers/gpu/drm/nouveau/include/nvif/push906f.h

## Purpose
Defines class 906F-style push-buffer subchannels and method/non-incrementing header helpers.

## Important APIs/Data Structures
- Macro/register families: `PUSH906F_SUBC_NV906F`, `PUSH906F_SUBC_NVC36F`, `PUSH906F_SUBC_NV902D`, `PUSH906F_SUBC_NV9039`, `PUSH906F_SUBC_NV90B5`, `PUSH906F_SUBC_NVA0B5`, `PUSH_HDR`, `PUSH_MTHD_INC`, `PUSH_MTHD_HDR`, `PUSH_NINC_INC`, `PUSH_NINC_HDR`, `PUSH_IMMD_HDR`.
- Defines 14 non-guard macro entries in this header.

## Control Flow
Push-buffer construction first reserves space through `PUSH_WAIT`, emits class-specific headers and method data with `PUSH_*` macros, and submits pending words through `PUSH_KICK`. Debug builds also track segment boundaries and print each emitted word.

## Dependencies
- Direct includes: `nvif/push.h`, `nvhw/class/cl906f.h`.
- Relies on the standard Linux/Nouveau include path to resolve those headers and on fixed-width integer types from the included layers.

## Integration Points
- Integrated with `nvif/chan.h` channel push state and class headers under `nvhw/class`.
- Used by display/engine command submission code to pack methods, non-incrementing methods, calls, jumps, and raw data into push buffers.

## Risks
Push-buffer helpers depend on exact word counts, segment bounds, class header encodings, and method increments. Incorrect sizes or method ordering can corrupt the command stream and may only fail asynchronously on the GPU.

## Test/Build Signals
- Build signal: protected by an include guard.
- debug push builds (`CONFIG_NOUVEAU_DEBUG_PUSH` where present) add bounds checking and command tracing around emitted words.
