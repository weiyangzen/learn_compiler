# Research: sources/linux/kernel/bpf/preload/iterators/Makefile

## Purpose
This Makefile builds the BPF iterator object used by preload and generates lightweight skeleton headers for little-endian and big-endian targets.

## Important APIs/Data Structures
Key variables include `OUTPUT`, `CLANG`, `LLC`, `LLVM_STRIP`, `TOOLS_PATH`, `BPFTOOL_SRC`, `LIBBPF_SRC`, `BPFTOOL`, `BPFOBJ`, `INCLUDES`, and `CFLAGS`. Primary targets are `all`, `big`, `clean`, `iterators.lskel-%.h`, `$(OUTPUT)/%/iterators.bpf.o`, libbpf archive, and bootstrap bpftool.

## Control Flow
The default target builds `iterators.lskel-little-endian.h`; `big` builds `iterators.lskel-big-endian.h`. The BPF object rule compiles `iterators.bpf.c` with `clang --target=bpf -m<endian>`, strips debug info, and stores the result under `.output`. The skeleton rule runs `bpftool gen skeleton -L` on the object. The Makefile can build local libbpf headers/archive and bootstrap bpftool as prerequisites.

## Dependencies
It depends on clang/LLVM strip, kernel tools libbpf, bpftool bootstrap, UAPI headers, and GNU make/Kbuild-style variables.

## Integration Points
The generated headers are included by `bpf_preload_kern.c` based on byte order. The BPF C source uses libbpf helper headers and kernel UAPI definitions.

## Risks
Generated skeletons encode byte order, BTF, and program bytecode, so stale headers can diverge from `iterators.bpf.c`. Toolchain path or bootstrap failures block regeneration. `clean` removes `.output` and an `iterators` path but leaves generated skeleton headers unless rebuilt or removed separately.

## Test/Build Signals
Build signals are successful libbpf bootstrap, BPF object compilation for little and big endian, and `bpftool gen skeleton -L` output. Runtime validation comes from the preload module successfully loading the generated skeleton.
