# Research: sources/linux/arch/arm/vdso/Makefile

## Purpose
This makefile builds the 32-bit ARM vDSO shared object, embeds validation steps, and runs a host-side post-processing tool to normalize ELF ABI flags so the result is usable by both soft-float and hard-float user space.

## Important APIs/data structures
- `include $(srctree)/lib/vdso/Makefile.include`: imports generic vDSO build helpers and validation logic.
- `hostprogs := vdsomunge`: declares the host utility used after link.
- `obj-vdso := vgettimeofday.o note.o`: vDSO object composition.
- Targets: `vdso.so`, `vdso.so.dbg`, `vdso.so.raw`, `vdso.lds`.
- `ccflags-y` and `ldflags-y`: compile/link policy for PIC shared code.
- Custom commands:
  - `cmd_vdsold_and_vdso_check`
  - `cmd_vdsomunge`

## Control flow
- Builds `vgettimeofday.o` and `note.o` with PIC and branch profiling disabled.
- Links them with `vdso.lds` into `vdso.so.raw`, then runs the generic `vdso_check`.
- Runs `vdsomunge` on the raw shared object to produce `vdso.so.dbg`, clearing problematic soft-float flags if present.
- Strips debug symbols with `objcopy -S` to generate the shipped `vdso.so`.
- Declares `vdso.o` as depending on `vdso.so`, so the embedded binary blob is always fresh.

## Dependencies
- Generic vDSO make support under `lib/vdso/Makefile.include`.
- Host build of `vdsomunge.c`.
- Source files `vgettimeofday.c`, `note.c`, and linker script `vdso.lds.S`.
- Build configuration `CONFIG_VDSO` and endian-dependent `CONFIG_CPU_ENDIAN_BE8`.

## Integration points
- Produces the `arch/arm/vdso/vdso.so` binary later embedded by `vdso.S`.
- Connects ARM-specific vDSO sources to generic kernel vDSO validation infrastructure.

## Risks
- The float-ABI post-processing step is architecture-specific and easy to overlook; without it some toolchains could produce a vDSO rejected by user-space ABI rules.
- Aggressive flag filtering and custom linker settings mean toolchain regressions can surface here first.

## Test/build signals
- Successful host build and execution of `vdsomunge`.
- Passing `cmd_vdso_check` on `vdso.so.raw`.
- Final artifacts `vdso.so.raw`, `vdso.so.dbg`, and stripped `vdso.so`.
