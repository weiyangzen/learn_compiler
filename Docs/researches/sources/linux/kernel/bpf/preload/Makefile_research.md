# Research: sources/linux/kernel/bpf/preload/Makefile

## Purpose
This Makefile builds the BPF preload kernel module object and adds the tools libbpf include path needed by the generated lightweight skeleton.

## Important APIs/Data Structures
The key variables are `LIBBPF_INCLUDE`, `obj-$(CONFIG_BPF_PRELOAD_UMD)`, `CFLAGS_bpf_preload_kern.o`, and `bpf_preload-objs`. It builds `bpf_preload.o` from `bpf_preload_kern.o`.

## Control Flow
Kbuild includes `bpf_preload.o` when `CONFIG_BPF_PRELOAD_UMD` is enabled. The compile flags add `tools/lib` headers so `bpf_preload_kern.c` can include generated skeleton support.

## Dependencies
The Makefile depends on Kbuild, the top-level `srctree`, `tools/lib`, and `CONFIG_BPF_PRELOAD_UMD`.

## Integration Points
It connects the Kconfig symbol to the module source and the generated iterator skeleton headers included by `bpf_preload_kern.c`.

## Risks
Incorrect include path handling can break skeleton includes. The Makefile assumes generated iterator skeleton headers are already present in the source tree or produced by the preload iterator build process.

## Test/Build Signals
Build signals are successful compilation of `bpf_preload_kern.o` with the libbpf skeleton internal headers available and linkage of `bpf_preload.o` under enabled preload configs.
