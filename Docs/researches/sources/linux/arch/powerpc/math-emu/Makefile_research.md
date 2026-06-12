# Research: sources/linux/arch/powerpc/math-emu/Makefile

## Purpose
Describes how the PowerPC software floating-point emulation objects are assembled into the kernel for different configuration modes. It separates a minimal "hardware unimplemented" set from the full emulation set and optionally adds the SPE IEEE-754 compatibility handler.

## Important APIs/Data Structures
Important build variables are `math-emu-common-objs`, `obj-$(CONFIG_MATH_EMULATION_HW_UNIMPLEMENTED)`, `obj-$(CONFIG_MATH_EMULATION_FULL)`, and `obj-$(CONFIG_SPE)`. File-specific CFLAGS also suppress builtin folding for `fabs` and selectively restore warnings for the large dispatcher files.

## Control Flow
Kbuild always defines the common object list, then conditionally appends either the minimal subset or the full per-instruction implementation set. If SPE is enabled, `math_efp.o` is added independently. Warning suppression is removed globally for this directory and re-added only to `math.o` and `math_efp.o` when extra warnings are requested.

## Dependencies
Depends on Kbuild config symbols such as `CONFIG_MATH_EMULATION_FULL`, `CONFIG_MATH_EMULATION_HW_UNIMPLEMENTED`, `CONFIG_SPE`, and `KBUILD_EXTRA_WARN`.

## Integration Points
This Makefile is the integration point that decides whether `do_mathemu()` can dispatch to full leaf emulators or only to the subset needed for hardware-declared unimplemented instructions. It also determines whether SPE emulation is present at all.

## Risks
Configuration skew is the main risk: if the object list and `math.c` decoder drift apart, an opcode can decode successfully but land on a stub or missing implementation. The warning suppression also means subtle prototype or unused-variable problems in this directory may be easier to miss.

## Test/Build Signals
Primary build signal is the object lists themselves; there are no local tests defined here. Runtime validation comes indirectly from whatever exception paths invoke `do_mathemu()` and `do_spe_mathemu()`.
