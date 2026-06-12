# Research: sources/linux/arch/loongarch/vdso/Makefile

## Purpose
This Makefile builds the LoongArch vDSO shared object, validates it, generates symbol-offset headers, and packages the final binary into `vdso.o` for kernel linkage.

## Important APIs/data structures
- `obj-vdso-y` list including `elf.o`, `vgetcpu.o`, `vgetrandom.o`, `vgetrandom-chacha.o`, `sigreturn.o`, and optionally `vgettimeofday.o`.
- Flag groups `ccflags-vdso`, `cflags-vdso`, `aflags-vdso`, `ldflags-y`.
- Helper script binding `gen-vdsosym := $(src)/gen_vdso_offsets.sh`.
- Targets `vdso.lds`, `vdso.so.dbg`, `vdso.so`, `include/generated/vdso-offsets.h`, and `vdso.o`.

## Control flow
- The file includes `lib/vdso/Makefile.include` for generic vDSO validation rules.
- It derives architecture-compatible compiler/assembler flags from `KBUILD_CFLAGS`, forcing `-O2`, no stack protector, no builtin assumptions, and `-D__VDSO__`.
- When the debug vDSO shared object is linked, the generated symbol-offset header is produced by piping `nm` output into `gen_vdso_offsets.sh`.
- `vdso.so` is then stripped from `vdso.so.dbg`, and `vdso.o` depends on the final shared object for embedding.

## Dependencies
- Generic vDSO build framework in `lib/vdso/Makefile.include`.
- Local linker script `vdso.lds.S` and symbol script `gen_vdso_offsets.sh`.
- Optional generic gettimeofday/getrandom generated include headers.

## Integration points
- Produces the LoongArch user-facing vDSO image that is embedded later by `vdso.S`.
- The generated `include/generated/vdso-offsets.h` is consumed by kernel code that needs symbol offsets inside the image.

## Risks
- vDSO builds are sensitive to compiler flags and ABI details; adding unsupported codegen features would break user-space entry points.
- The generated offset header depends on symbol naming conventions (`VDSO_*`) remaining stable.

## Test/build signals
- Build signals: successful `vdso.so.dbg` link plus `cmd_vdso_check`, generated `vdso-offsets.h`, and final `vdso.o`.
