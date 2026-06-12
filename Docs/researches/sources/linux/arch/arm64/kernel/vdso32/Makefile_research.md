# Research: sources/linux/arch/arm64/kernel/vdso32/Makefile

## Purpose
- Builds the compat 32-bit vDSO for arm64 systems that support AArch32 userspace.
- Sets up a largely standalone 32-bit toolchain and flags environment because the main kernel is 64-bit.

## Important APIs/Data Structures
- Defines `CC_COMPAT`, `LD_COMPAT`, `VDSO_CPPFLAGS`, `VDSO_CFLAGS`, `VDSO_AFLAGS`, and `VDSO_LDFLAGS`.
- Object sets include `note.o` and `vgettimeofday.o`, with output stages `vdso.so.raw`, `vdso32.so.dbg`, and stripped `vdso.so`.
- Uses the borrowed `../../../arm/vdso/vdsomunge` host tool.

## Control Flow
- Determines the compat compiler/linker, assembles a dedicated flag set, compiles C and assembly objects, links a raw shared object with the compat linker script, munges it through the arm helper, then strips the final `vdso.so`.

## Dependencies
- Depends on a compat-capable compiler toolchain, shared vDSO build helpers, the arm `vdsomunge` host tool, and arm/arm64 configuration flags such as `CONFIG_THUMB2_COMPAT_VDSO`.

## Integration Points
- Produces the compat vDSO binary embedded by `vdso32-wrap.S`.
- Shares the generic vDSO validation step with the rest of the kernel build while using arm-specific munging logic.

## Risks
- The 32-bit build intentionally cannot inherit normal arm64 kernel flags; mixing them would break older or incompatible compat toolchains.
- Thumb2 vs ARM build mode changes unwind properties and is intentionally controlled here.

## Test/Build Signals
- Separate `CC32`, `AS32`, `LD32`, and `MUNGE` rules make the compat build pipeline explicit.
- The Makefile’s large custom flag block is itself a signal that this artifact is unusually sensitive to toolchain drift.
