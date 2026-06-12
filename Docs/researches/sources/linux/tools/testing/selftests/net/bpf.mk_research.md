# Research: sources/linux/tools/testing/selftests/net/bpf.mk

## Purpose
This make fragment builds BPF object files for networking selftests and builds a local libbpf dependency used for BPF samples.

## Important APIs/Data Structures
Key variables include `CLANG`, `SCRATCH_DIR`, `BUILD_DIR`, `BPFDIR`, `APIDIR`, `BPFOBJ`, `MAKE_DIRS`, `CLANG_TARGET_ARCH`, `CLANG_SYS_INCLUDES`, and `BPF_PROG_OBJS`. The `get_sys_includes` macro extracts host compiler include paths and RISC-V bit-width defines.

## Control Flow
The fragment creates build directories, computes clang target/system include flags, converts `*.bpf.c` files into `$(OUTPUT)/%.o` using `clang --target=bpf`, and builds/installs libbpf headers into the scratch directory when `$(BPFOBJ)` is stale.

## Dependencies
It depends on clang, make, libbpf source under `tools/lib/bpf`, UAPI BPF headers, sed/grep/awk, and the top-level kernel source layout.

## Integration Points
The top-level net Makefile includes this fragment. BPF-based tests such as `bpf_offload.py` rely on compiled sample `.bpf.o` files produced by this machinery.

## Risks
Cross-compile handling depends on `CROSS_COMPILE` naming. Host include extraction is intentionally broad and can vary across distributions. Missing clang or libbpf source breaks BPF object builds.

## Test/Build Signals
Success emits `BPF_PROG` build messages and produces BPF `.o` files plus `libbpf.a`. Failures usually show clang target/include errors or libbpf build errors.
