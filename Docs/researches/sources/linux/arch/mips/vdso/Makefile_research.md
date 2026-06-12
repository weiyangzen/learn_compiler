# Research: sources/linux/arch/mips/vdso/Makefile

## Purpose
Describes how the MIPS vDSO objects are compiled, linked, ABI-specialized, validated, and converted into image objects that the kernel can embed.

## Important APIs/Data Structures
- `obj-vdso-y` = `elf.o vgettimeofday.o sigreturn.o`
- `ccflags-vdso` = `\`
- `ccflags-vdso` = `-DBUILD_VDSO32`
- `cflags-vdso` = `$(ccflags-vdso) \`
- `aflags-vdso` = `$(ccflags-vdso) \`
- `CFLAGS_vgettimeofday.o` = `-include $(c-gettimeofday-y)`
- `CFLAGS_vgettimeofday-o32.o` = `-include $(src)/config-n32-o32-env.c -include $(c-gettimeofday-y)`
- `CFLAGS_vgettimeofday-n32.o` = `-include $(src)/config-n32-o32-env.c -include $(c-gettimeofday-y)`

## Control Flow
- Build flow is declarative rather than procedural: `obj-vdso-y` drives `elf.o vgettimeofday.o sigreturn.o`; `ccflags-vdso` drives `\`; `ccflags-vdso` drives `-DBUILD_VDSO32`; `cflags-vdso` drives `$(ccflags-vdso) \`; `aflags-vdso` drives `$(ccflags-vdso) \`.
- Visible rule edges: `include $(srctree)/lib/vdso/Makefile.include

obj-vdso-y` <- `= elf.o vgettimeofday.o sigreturn.o`; `ccflags-vdso` <- `= \`; `ifndef CONFIG_64BIT
ccflags-vdso += -DBUILD_VDSO32
endif

#
# The -fno-jump-tables flag only prevents the compiler from generating
# jump tables but does not prevent the compiler from emitting absolute
# offsets.
cflags-vdso` <- `= $(ccflags-vdso) \`; `aflags-vdso` <- `= $(ccflags-vdso) \`.

## Dependencies
- Build-time dependencies are gated by: `CONFIG_64BIT`, `CONFIG_MIPS_DISABLE_VDSO`, `CONFIG_MIPS32_O32`, `CONFIG_MIPS32_N32`.

## Integration Points
- Build integration: `obj-vdso-y` attaches `elf.o vgettimeofday.o sigreturn.o` to the active build graph.
- Build integration: `hostprogs` attaches `genvdso` to the active build graph.
- Build integration: `targets` attaches `$(obj-vdso-y)` to the active build graph.
- Build integration: `targets` attaches `vdso.lds` to the active build graph.
- Build integration: `targets` attaches `vdso.so.dbg.raw vdso.so.raw` to the active build graph.
- Build integration: `targets` attaches `vdso.so.dbg vdso.so` to the active build graph.

## Risks
- Behavior is configuration-dependent, so uncommon ABI or SoC combinations can diverge from the best-tested path.
- Small metadata mistakes here can remove whole objects from the build or select incompatible feature combinations without obvious local errors.
- vDSO code must preserve userspace ABI, ELF shape, and relocation-free constraints simultaneously, so even minor cleanups can break old toolchains or loaders.

## Test/Build Signals
- Build participation is explicit through `obj-vdso-y`, `CFLAGS_vgettimeofday.o`, `CFLAGS_vgettimeofday-o32.o`, `CFLAGS_vgettimeofday-n32.o`, `CFLAGS_REMOVE_vgettimeofday.o`, `CFLAGS_REMOVE_vdso.o`, `hostprogs`, `targets`.
- For host tools, successful compilation and correct processing of representative ELF inputs are the relevant build signals.
- Build wiring is visible in the file itself, which makes `make` graph regressions easier to spot than pure runtime-only defects.
