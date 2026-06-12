# Research: sources/linux/tools/sched_ext/Makefile

## Purpose
This Makefile builds the C sched_ext example schedulers and their BPF components. It generates `vmlinux.h`, compiles `.bpf.c` programs, produces skeleton and subskeleton headers, links userspace loaders with libbpf, and installs resulting scheduler binaries.

## Important APIs/Data Structures
Major variables include `OUTPUT_DIR`, `OBJ_DIR`, `INCLUDE_DIR`, `SCXOBJ_DIR`, `BINDIR`, `BPFOBJ`, `BPFTOOL`, `VMLINUX_BTF`, `CFLAGS`, and `BPF_CFLAGS`. `c-sched-targets` enumerates schedulers such as `scx_cpu0`, `scx_qmap`, `scx_central`, `scx_flatcg`, and `scx_pair`.

## Control Flow
The build first establishes compiler selection, including LLVM target handling. It builds host and target libbpf as needed, builds bpftool, generates `vmlinux.h` from a discovered or supplied BTF source, compiles each BPF object with clang `-target bpf`, links BPF objects through bpftool, emits skeletons, then compiles and links each userspace scheduler against libbpf.

## Dependencies
It depends on clang for BPF, GCC or clang for userspace, libelf, zlib, pthreads, tools libbpf, bpftool, kernel BTF, generated autoconf headers when present, and shared sched_ext headers under `include/scx`.

## Integration Points
It integrates tightly with Linux `tools/` build includes, `tools/lib/bpf`, `tools/bpf/bpftool`, generated kernel headers, and BPF skeleton APIs consumed by the C loaders.

## Risks
The build fails early if no `VMLINUX_BTF` candidate exists. Cross builds require careful host/target separation. Skeleton generation performs repeated bpftool object linking plus `diff` as a consistency check, so bpftool or verifier incompatibilities stop the build.

## Test/Build Signals
Success produces binaries under `$(OUTPUT_DIR)/bin`. `help` documents build/install/clean usage. The `GEN-SKEL`, `CLNG-BPF`, and final C link steps are key progress signals; `.DELETE_ON_ERROR` removes failed targets.
