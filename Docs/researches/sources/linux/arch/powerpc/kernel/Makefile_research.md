# Research: sources/linux/arch/powerpc/kernel/Makefile

## Purpose
Defines how the PowerPC kernel core is built, which objects are always linked, which ones are gated by Kconfig options, and which translation units require special compiler or sanitizer handling during early boot and low-level exception paths.

## Important APIs/Data Structures
- Primary interface is Kbuild variables such as `obj-*`, `CFLAGS_*`, `KASAN_SANITIZE_*`, and `always-*` rather than C symbols.

## Control Flow
Kbuild evaluates conditional `obj-*`, `obj32-*`, and `obj64-*` assignments to select architecture objects such as `align.o`, `cacheinfo.o`, the VDSO wrappers, Book3S/Book3E CPU setup objects, and optional subsystems like EEH, RTAS, KVM guest support, and secure boot support. It also applies per-object flags to suppress tracing, sanitizers, stack protectors, or latent entropy on code that runs before the kernel environment is fully established.

## Dependencies
- Build variables: `obj-y`, `obj-$()`, `CFLAGS_*`, `KASAN_SANITIZE_*`, `KCSAN_SANITIZE_*`, `always-*`, `targets`, `clean-files`

## Integration Points
Integrates with Kconfig symbols across PowerPC variants, the generic kernel build, the VDSO subdirectory, the prom trampoline check script, and sanitizer/tracing infrastructure. The forced dependencies on `vdso32_wrapper.o` and `vdso64_wrapper.o` tie this Makefile to generated VDSO ELF artifacts.

## Risks
A bad object list or per-file flag can break early boot, instrument code that must run with translations off, or omit variant-specific setup code. Because many paths are configuration dependent, regressions can stay hidden until a specific platform or sanitizer mix is built.

## Test/Build Signals
Strong build signals come from successful `arch/powerpc/kernel` compilation under multiple configs, especially `CONFIG_PPC32`, `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_*`, `CONFIG_PPC_E500`, `CONFIG_VDSO32`, `CONFIG_KASAN`, `CONFIG_KPROBES`, and `CONFIG_PPC_OF_BOOT_TRAMPOLINE`.
