# Research: sources/linux/arch/powerpc/mm/kasan/Makefile

## Purpose
Defines which PowerPC KASAN support objects are compiled for each MMU family and disables instrumentation that would be unsafe during early KASAN bring-up.

## Important APIs and Data Structures
- Not a code file; its substantive data is the object selection matrix:
  `init_32.o`, `8xx.o`, `book3s_32.o`, `init_book3s_64.o`, and `init_book3e_64.o`.
- Build flags `KASAN_SANITIZE := n` and `KCOV_INSTRUMENT := n` are the important “APIs” here because they shape how the generated objects behave at boot.

## Control Flow
Kbuild selects one or more source files based on `CONFIG_PPC32`, `CONFIG_PPC_8xx`, `CONFIG_PPC_BOOK3S_32`, `CONFIG_PPC_BOOK3S_64`, and `CONFIG_PPC_BOOK3E_64`. Instrumentation is globally disabled for this directory so the code that establishes KASAN shadow mappings is not recursively sanitized or covered.

## Dependencies
Depends on Kbuild configuration symbols exported by the PowerPC architecture. The selected objects themselves depend on early MMU state and memblock, which is why instrumentation suppression matters.

## Integration Points
This file is the build-time entry point that wires the architecture-specific KASAN initialization variants into the kernel. It decides which implementation overrides the weak generic helpers in `init_32.c`.

## Risks
Selecting the wrong object for a given MMU family would produce either missing symbols or incorrect shadow mapping logic at boot. Re-enabling KASAN or KCOV instrumentation here would likely create recursive faults before KASAN is fully initialized.

## Test and Build Signals
The strongest signal is successful Kbuild object selection under the relevant config combinations. The explicit `KASAN_SANITIZE := n` and `KCOV_INSTRUMENT := n` lines are deliberate build-safety constraints.
