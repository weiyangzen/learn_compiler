# Research: sources/linux/tools/testing/selftests/powerpc/include/vsx_asm.h

## Purpose
Supplies VSX assembly helpers for loading and storing groups of VSX registers from a memory buffer in a consistent layout.

## Important APIs/Data Structures
Exports assembly routines/macros centered on `load_vsx` and `store_vsx`, using `lxvd2x` and `stxvd2x` over 16-byte increments to transfer VSX register contents.

## Control Flow
A VSX test prepares an expected memory image, calls `load_vsx` to populate registers, runs code that may be interrupted or preempted, and calls `store_vsx` or `check_vsx` logic to compare the saved state.

## Dependencies
Includes `basic_asm.h` and requires VSX instruction support from assembler, compiler flags, and runtime hardware.

## Integration Points
Consumed by `math/vsx_asm.S` and VSX preemption tests. It is the common register transfer layer between C buffers and VSX machine state.

## Risks
VSX register numbering and 16-byte layout must match the C-side buffers. Running these helpers without VSX HWCAP gating can produce illegal instruction failures.

## Test/Build Signals
Successful assembly and stable VSX preemption test results indicate the helpers preserve the intended state layout and integrate with the math Makefile flags.
