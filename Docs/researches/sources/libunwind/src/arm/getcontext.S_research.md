# Research: sources/libunwind/src/arm/getcontext.S

## Purpose
This assembly stub captures ARM core register state into a `ucontext`-shaped buffer so libunwind can bootstrap local unwinding without a full libc `getcontext()` implementation.

## Important APIs/Data Structures
- `_Uarm_getcontext` is the exported symbol.
- `offsets.h` supplies the per-field byte offsets into the saved Linux or FreeBSD context layout.
- The routine stores core registers and arranges the saved PC/LR values the unwind code expects.

## Control Flow
The function temporarily saves scratch registers, stores the live general-purpose register set into the caller buffer using the generated offsets, records stack and return state, restores temporaries, and returns control to the caller. The saved layout is intentionally tailored to libunwind rather than to a complete libc context API.

## Dependencies
- Depends on `offsets.h` and exact architecture ABI conventions.
- Consumed by the trace and local-unwind bootstrap paths.
- Direct includes in the file: `"offsets.h"`.

## Integration Points
- This stub is the assembly companion to `Ginit_local.c` and `Gtrace.c`, which expect a context buffer laid out according to these stores.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Partial-context stubs are efficient but easy to misuse outside the narrow calling convention the comments describe.
- Any mismatch between saved offsets and the consuming C code yields silent unwind corruption.
- The listed source is 63 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. The file is a build-time architecture source and is usually validated only by successful local tracing or unwind startup.
