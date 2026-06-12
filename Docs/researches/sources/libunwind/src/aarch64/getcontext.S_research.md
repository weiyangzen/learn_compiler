# Research: sources/libunwind/src/aarch64/getcontext.S

## Purpose
This assembly stub captures the minimal AArch64 machine context needed for fast tracing rather than implementing a full POSIX `getcontext()`.

## Important APIs/Data Structures
- `_Uaarch64_getcontext_trace` is the hidden function symbol exported here.
- `offsets.h` supplies the byte offsets used to store FP, SP, and PC into the caller-provided context object.
- The routine writes only `x29`, `sp`, and `x30`-derived PC state, intentionally omitting a full register save.

## Control Flow
The function stores FP, computes and stores SP, stores LR into the saved PC slot to exclude the tracing call itself, then returns immediately. There is no stack frame construction beyond what the assembler directives expose.

## Dependencies
- Depends on `offsets.h` and exact architecture ABI conventions.
- Consumed by the trace and local-unwind bootstrap paths.
- Direct includes in the file: `"offsets.h"`.

## Integration Points
- This stub is the assembly companion to `Ginit_local.c` and `Gtrace.c`, which expect a context buffer laid out according to these stores.
- The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant.

## Risks
- Partial-context stubs are efficient but easy to misuse outside the narrow calling convention the comments describe.
- Any mismatch between saved offsets and the consuming C code yields silent unwind corruption.
- The listed source is 52 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the AArch64 source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-aarch64.la` variant. The file is a build-time architecture source and is usually validated only by successful local tracing or unwind startup.
