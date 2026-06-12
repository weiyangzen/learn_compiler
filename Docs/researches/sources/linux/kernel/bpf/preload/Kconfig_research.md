# Research: sources/linux/kernel/bpf/preload/Kconfig

## Purpose
This Kconfig file defines the optional BPF preload feature, which builds a kernel module containing embedded BPF iterator programs pinned into bpffs for debugging and introspection of BPF maps and programs.

## Important APIs/Data Structures
It defines `BPF_PRELOAD` as a menuconfig and `BPF_PRELOAD_UMD` as the module tristate. There are no C APIs here, but these symbols control compilation of the preload module and embedded iterator skeleton.

## Control Flow
Configuration flow requires `BPF`, `BPF_SYSCALL`, and `!COMPILE_TEST` before exposing `BPF_PRELOAD`. When enabled, `BPF_PRELOAD_UMD` defaults to module build and selects the kernel module that loads the embedded iterator programs.

## Dependencies
The file depends on Kconfig symbols `BPF`, `BPF_SYSCALL`, and `COMPILE_TEST`.

## Integration Points
`preload/Makefile` consumes `CONFIG_BPF_PRELOAD_UMD` to build `bpf_preload.o`. Runtime integration happens through `bpf_preload_kern.c` and the generated iterator skeleton headers.

## Risks
The `!COMPILE_TEST` dependency intentionally prevents broad allmodconfig/allyesconfig exposure. If dependency rules drift from code requirements, builds may either miss coverage or attempt to build preload without BPF syscall support.

## Test/Build Signals
Build signals are Kconfig visibility and module compilation with `CONFIG_BPF_PRELOAD=y` and `CONFIG_BPF_PRELOAD_UMD=m/y`. Runtime signals are bpffs debug iterator files appearing only when the module loads successfully.
