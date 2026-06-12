# Research: sources/linux/arch/parisc/include/asm/video.h

## Purpose
Extends the generic video header with the PA-RISC primary-video-device probe hook when STI/video support is enabled.

## Important APIs/Data Structures
Notable data structures include `device`. Key callable interfaces are `video_is_primary_device`. Important macros/constants include `_ASM_VIDEO_H_`, `video_is_primary_device`.

## Control Flow
There is no runtime path in this header; its control flow is entirely compile-time and preprocessor-driven. Conditional blocks choose the ABI width, feature-specific declarations, or architecture-specific inline helper body that downstream code will see.

## Dependencies
Direct dependencies visible in the file include `linux/types.h`, `asm-generic/video.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header plugs PA-RISC STI/video probing into the shared video helper layer, letting generic consumers call `video_is_primary_device()` only when both core STI and video support are built.

## Risks
This file sits close to architecture internals, so mismatches with the corresponding assembly, CPU conventions, or generic kernel expectations can cause low-level failures that are hard to diagnose.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
