# Research: sources/linux/lib/crypto/mpi/Makefile

## Purpose

`mpi/Makefile` defines the object list for the kernel multi-precision integer library under `lib/crypto/mpi`.

## Important APIs and Data Structures

- `obj-$(CONFIG_MPILIB) = mpi.o` builds the MPI library aggregate when enabled.
- `mpi-y` lists the component objects that are linked into `mpi.o`.
- Listed generic low-level limb helpers include add, subtract, multiply by one limb, multiply-add variants, left shift, and right shift objects.

## Control Flow

Kbuild reads this file, checks `CONFIG_MPILIB`, and if enabled links the `mpi-y` component object files into the composite `mpi.o`. There is no runtime control flow.

## Dependencies

The file depends on Kbuild composite-object syntax and the `CONFIG_MPILIB` Kconfig symbol. Every filename in `mpi-y` must correspond to a source file in this directory or a generated/architecture-selected object.

## Integration Points

This Makefile connects MPI arithmetic sources to the kernel build. Higher-level crypto code that requires large integer arithmetic depends on `CONFIG_MPILIB` causing this object set to be built.

## Risks

Omitting a low-level limb object can create unresolved symbols in MPI arithmetic. Adding architecture-specific alternatives requires careful object selection to avoid duplicate symbols. The Makefile must stay synchronized with available source files.

## Test and Build Signals

Build signals include `mpi.o` appearing only when `CONFIG_MPILIB` is enabled and all listed limb helpers linking successfully. Runtime signals come indirectly from MPI users and any MPI arithmetic tests exercising add, subtract, shifts, and multiplication helpers.
