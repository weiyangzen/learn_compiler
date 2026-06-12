# Research: sources/linux/arch/x86/include/asm/unistd.h

## Purpose
Defines the x86 architecture-side syscall table selection and legacy syscall feature macros used by generic syscall infrastructure and compat layers.

## Important APIs/Data Structures
The file chooses among `asm/unistd_32.h`, `asm/unistd_64.h`, `asm/unistd_64_x32.h`, and `asm/unistd_32_ia32.h`, then exports `NR_syscalls`, `IA32_NR_syscalls`, and `X32_NR_syscalls` as appropriate. It also sets many `__ARCH_WANT_*` feature macros that request legacy syscall implementations such as old `stat`, `select`, `mmap`, `socketcall`, `fork`, `vfork`, and compat `preadv/pwritev` variants.

## Control Flow
The only flow is compile-time selection: on `CONFIG_X86_32`, the kernel exposes the native 32-bit syscall numbering and related wants; otherwise it wires up native 64-bit plus x32 and IA32 compat numbering and feature requests. Generic syscall code later sees these macros and includes or excludes implementation stubs accordingly.

## Dependencies
It depends on `uapi/asm/unistd.h` and the architecture-specific generated syscall-number headers. Behavior is shaped by `CONFIG_X86_32`.

## Integration Points
This header sits at the interface between arch syscall numbering and generic syscall implementation selection. Compat syscalls, libc expectations, audit tooling, and syscall dispatch tables all depend on the numbering and feature macros established here.

## Risks
Because the file encodes ABI commitments, accidental changes affect userspace compatibility immediately. The many `__ARCH_WANT_*` flags also make it easy to keep obsolete entry points alive unintentionally or to break old userspace if a required compat macro disappears.

## Test/Build Signals
Build-time success indicates the generated syscall headers are present and the generic syscall layer accepts the selected feature macros. Runtime validation comes from syscall table sizes and correct dispatch for native, IA32 compat, and x32 ABIs.
