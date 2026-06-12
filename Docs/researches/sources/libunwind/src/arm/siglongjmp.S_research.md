# Research: sources/libunwind/src/arm/siglongjmp.S

## Purpose
This assembly file provides placeholder continuation symbols for the architecture-specific setjmp/siglongjmp support library.

## Important APIs/Data Structures
- The file exports `_UI_siglongjmp_cont` and `_UI_longjmp_cont`.
- Both symbols simply return immediately (`ret` on AArch64, `bx lr` on ARM).
- Linux builds also emit a non-executable-stack note section.

## Control Flow
There is effectively no control flow beyond an immediate return. The symbols exist so higher-level setjmp/longjmp support can link against a target-specific continuation symbol even though this port currently uses a dummy implementation.

## Dependencies
- Integrated into `libunwind-setjmp` via the architecture-specific additions in `src/Makefile.am`.
- Depends only on the assembler and, on Linux, the ELF note section convention for stack markings.

## Integration Points
- This is not part of ordinary stack walking, but it is part of the same architecture support surface that the build enables for setjmp integration.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- The dummy implementation is intentionally minimal, so anyone expecting full continuation semantics from this symbol will be disappointed.
- Because it links cleanly, placeholder behavior can survive unnoticed until a setjmp-specific path is exercised.
- The listed source is 12 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The main build signal is that `src/Makefile.am` adds this source to the setjmp library for the corresponding architecture. There are no self-checks in the assembly file.
