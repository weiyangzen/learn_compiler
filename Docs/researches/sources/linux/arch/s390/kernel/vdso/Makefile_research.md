# Research: sources/linux/arch/s390/kernel/vdso/Makefile

## Purpose
- Defines how the s390 vDSO shared object and its wrapper object are compiled, linked, stripped, validated, and mined for exported symbol offsets.

## Important APIs and Data Structures
- `obj-vdso` and `obj-cvdso`: split assembly-side wrapper objects from C-side helper objects.
- `KBUILD_CFLAGS_VDSO` / `KBUILD_AFLAGS_VDSO`: special compiler flags that force PIC, remove profiling/stack-protector settings, and apply vDSO-specific constraints.
- `vdso.so.dbg`, `vdso.so`, `vdso_wrapper.o`, and `include/generated/vdso-offsets.h` are the primary generated artifacts.

## Control Flow
- Includes `lib/vdso/Makefile.include` for generic vDSO checks, defines assembly/C compilation rules, and forces `vdso_wrapper.o` to depend on the final `vdso.so` because it `incbin`s the binary.
- Links `vdso.so.dbg` using `vdso.lds` plus all vDSO/cvDSO objects, then runs the generic vDSO checker.
- Strips the debug ELF into `vdso.so`, and runs `nm | gen_vdso_offsets.sh | sort` to generate `include/generated/vdso-offsets.h`.

## Dependencies
- Generic vDSO build support, `gen_vdso_offsets.sh`, the s390 linker script `vdso.lds.S`, and optional generic getrandom C include fragments.
- Kbuild flag plumbing and architecture/compiler support for PIC shared objects.

## Integration Points
- `vdso_wrapper.S` embeds `vdso.so` into the kernel image.
- Generated offsets are used by kernel-side vDSO lookup code and ABI glue.

## Risks
- The vDSO build uses a constrained flag set; accidental leakage of profiling, stack-protector, or non-PIC options can break ABI assumptions or runtime behavior.
- Because the wrapper `incbin`s the final ELF, dependency mistakes can produce stale embedded images.

## Test/Build Signals
- Successful creation and validation of `vdso.so.dbg`, `vdso.so`, and `include/generated/vdso-offsets.h` are the main build signals.
- Runtime validation is indirect: functioning vDSO calls and correct symbol offsets.
