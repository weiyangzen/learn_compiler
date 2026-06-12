# Research: sources/linux/tools/testing/selftests/sched_ext/Makefile

## Purpose
Builds the sched_ext selftest runner, all C test objects, BPF scheduler objects, generated skeletons, libbpf, and a host bpftool needed for skeleton generation.

## Important APIs/Data Structures
Important variables define repo/tool/libbpf/bpftool paths, output/object/include directories, `VMLINUX_BTF`, `BPF_CFLAGS`, `CFLAGS`, `LDFLAGS`, `all_test_bpfprogs`, `auto-test-targets`, and `testcase-targets`. Rules generate `vmlinux.h`, compile `%.bpf.c` to BPF objects, generate `.skel.h` and `.subskel.h`, compile each C testcase, and link `runner`.

## Control Flow
The flow first includes kernel build helpers and `../lib.mk` with overridden targets, locates BTF, builds libbpf and bpftool, emits `vmlinux.h`, builds BPF objects and skeletons for every `.bpf.c`, compiles `runner.c`, `util.c`, and each testcase, then links the runner with all object files so constructors register tests.

## Dependencies
Depends on clang with BPF target, bpftool, libbpf, zlib, elf, zstd, pthread, kernel BTF from vmlinux or `/sys/kernel/btf/vmlinux`, and sched_ext headers under `tools/sched_ext/include`.

## Integration Points
This is the central integration point for every listed sched_ext C and BPF file. Generated skeletons are consumed by C tests; constructor-registered test objects are consumed by `runner.c`.

## Risks
Builds are sensitive to BTF availability, cross-compile include paths, kernel/header compatibility, and clang BPF warnings. All C tests depend on all generated BPF skeletons by default, increasing rebuild scope.

## Test/Build Signals
Build pass is the generated `runner` binary. Runtime pass is `runner` returning zero after serially running registered sched_ext tests.
