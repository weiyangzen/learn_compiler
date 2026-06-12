# Research: sources/linux/samples/bpf/Makefile

## Purpose
Builds the Linux BPF sample programs, BPF object files, libbpf dependency, bpftool bootstrap, generated syscall headers, generated `vmlinux.h`, and linked skeletons.

## Important APIs/Data Structures
Key variables include `tprogs-y`, per-program `*-objs`, `always-y`, `LIBBPF_*`, `BPFTOOL*`, `TPROGS_CFLAGS`, `BPF_EXTRA_CFLAGS`, `VMLINUX_BTF`, `CLANG_SYS_INCLUDES`, `LINKED_SKELS`, and pattern rules for `%.bpf.o` and legacy `%.o` BPF objects.

## Control Flow
The Makefile registers user tools, kernel/BPF objects, toolchain checks, libbpf and bpftool builds, and BPF compile pipelines. CO-RE style `.bpf.c` files compile directly with clang `--target=bpf`; older samples compile C to LLVM IR, optimize/disassemble, then lower with `llc`.

## Dependencies
Depends on clang/llc/opt/llvm-dis/llvm-objcopy/llvm-readelf, pahole for BTF when available, libelf/zlib, kernel headers, tools/lib/bpf, tools/bpf/bpftool, vmlinux BTF or provided `VMLINUX_H`, and selftest helper objects.

## Integration Points
Included by kbuild for `samples/bpf` and includes `Makefile.target` for user program compilation. It connects named sample userspace programs to their BPF object counterparts and generated skeletons.

## Risks
The build is sensitive to toolchain capabilities, include paths, architecture-specific flags, and BTF availability. Pattern rules may accidentally apply to unrelated `.c` files in the directory. Missing kernel headers or `vmlinux` BTF produces explicit errors.

## Test/Build Signals
Signals include successful `make M=samples/bpf`, `verify_target_bpf`, libbpf and bpftool builds, generated `vmlinux.h`, generated `syscall_nrs.h`, and object files such as `hbm_out_kern.o`, `lwt_len_hist.bpf.o`, and `map_perf_test.bpf.o`.
