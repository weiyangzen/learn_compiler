# Research: sources/linux/tools/testing/selftests/hid/Makefile

## Purpose
Builds HID selftest binaries, BPF objects/skeletons, bpftool/libbpf dependencies, and registers hid-tools shell test wrappers.

## Important APIs/Data Structures
Declares HID shell `TEST_PROGS`, `TEST_FILES`, generated programs `hid_bpf` and `hidraw`, libbpf/bpftool build paths, `VMLINUX_BTF` discovery, BPF compile rules, skeleton generation, and custom clean behavior.

## Control Flow
Includes kernel build helpers, overrides lib.mk targets, builds libbpf and host bpftool as needed, generates `vmlinux.h`, compiles BPF objects with clang or GCC rule, generates skeleton headers, then builds user binaries.

## Dependencies
Requires kernel tool sources, libelf/zlib/rt/pthread, BTF source (`vmlinux` or `/sys/kernel/btf/vmlinux`), compiler toolchain, and often clang for BPF.

## Integration Points
Connects HID BPF/hidraw binaries and Python hid-tools wrappers into kselftest.

## Risks
Build fails early if no VMLINUX_BTF path exists. Cross-compilation adds separate host/tool build paths that must stay consistent.

## Test/Build Signals
Build messages show libbpf, bpftool, vmlinux.h, BPF object, skeleton, object, and binary generation; clean removes scratch/tool artifacts.
