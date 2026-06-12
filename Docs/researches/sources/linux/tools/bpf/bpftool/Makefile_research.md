# Research: sources/linux/tools/bpf/bpftool/Makefile

## Purpose
This Makefile builds `bpftool`, its bootstrap variant, generated BPF skeletons, local libbpf copies, documentation targets, install targets, and clean rules. It handles optional LLVM/libbfd/libcap/crypto/zstd feature support.

## Important APIs/Data Structures
Important variables include `BPF_DIR`, `LIBBPF_OUTPUT`, `BOOTSTRAP_OUTPUT`, `LIBBPF`, `LIBBPF_BOOTSTRAP`, `FEATURE_TESTS`, `SRCS`, `OBJS`, `BPFTOOL_BOOTSTRAP`, and `VMLINUX_BTF`. It defines separate host and target CFLAGS/LDFLAGS for bootstrap generation.

## Control Flow
The Makefile first builds libbpf and bootstrap libbpf into output subdirectories, copying internal headers needed by bpftool. Feature detection controls JIT disassembly support and crypto/signing support. If BTF and clang CO-RE support exist, it generates `vmlinux.h`, compiles skeleton BPF objects, and emits skeleton headers with bootstrap bpftool. The final `bpftool` links all selected objects with libbpf and optional libraries.

## Dependencies
Dependencies include libbpf sources, libelf, zlib, optional zstd, optional libcap, optional OpenSSL crypto, optional LLVM or libbfd/opcodes, clang/LLVM strip for skeletons, and kernel BTF or supplied `VMLINUX_H`.

## Integration Points
It is invoked from the top-level `tools/bpf/Makefile` or directly in `tools/bpf/bpftool`. It also descends into Documentation and installs bash completion. Generated skeleton headers are consumed by selected bpftool object files.

## Risks
Feature-dependent source filtering can silently disable functionality such as JIT disassembly or signing. Bootstrap and target libbpf builds must stay separate to avoid host/target contamination. BTF skeleton generation depends on a usable vmlinux BTF path and clang CO-RE support.

## Test/Build Signals
Primary signals are successful `bpftool` and optional `bootstrap` builds. Feature output should reflect intended LLVM/libbfd/libcap/crypto support. Install targets should place the binary under `sbin` and completion under the configured bash completion directory.
