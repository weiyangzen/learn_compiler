# Research: sources/linux/arch/mips/power/Makefile

## Purpose
This Makefile wires the MIPS hibernation support objects into the build when hibernation is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_HIBERNATION) += cpu.o hibernate.o hibernate_asm.o`

## Control flow
At build time, enabling `CONFIG_HIBERNATION` causes the common MIPS suspend/hibernate CPU-state save/restore code and the resume assembly helper to be compiled and linked.

## Dependencies
- Kconfig symbol `CONFIG_HIBERNATION`.
- Standard Kbuild recursion.

## Integration points
- Couples the C and assembly pieces of MIPS hibernation support so the architecture resume path is complete when selected.

## Risks
- Very low complexity; issues here would mostly be missing object coverage if a file is renamed or hibernation dependencies change.

## Test/build signals
- Successful build of `cpu.o`, `hibernate.o`, and `hibernate_asm.o` when hibernation is enabled is the primary signal.
