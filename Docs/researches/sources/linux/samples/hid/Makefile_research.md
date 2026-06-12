# Research: sources/linux/samples/hid/Makefile

## Purpose

Complex kbuild makefile for HID-BPF samples, building userspace loaders, BPF objects, libbpf, bpftool, vmlinux.h, and generated skeleton headers.

## Important APIs and Data Structures

Defines `tprogs-y` loaders, libbpf/bpftool paths, tool variables (`CLANG`, `LLC`, `OPT`, etc.), BTF probing variables, BPF object rules, skeleton generation rules, and dependencies from loader objects to `.skel.h` headers.

## Control Flow

The makefile verifies LLVM BPF support, builds libbpf and bootstrap bpftool, creates `vmlinux.h` from BTF or a supplied header, compiles `.bpf.c` files to BPF objects, links them into skeleton headers, then builds target userspace programs with libbpf.

## Dependencies

Depends on kernel samples kbuild, LLVM with BPF backend, bpftool, libbpf, elf/zlib libraries, vmlinux BTF or `VMLINUX_H`, architecture-specific include fixes, and optional pahole/BTF tooling.

## Integration Points

Integrates `hid_mouse` and `hid_surface_dial` loaders with their BPF programs and generated skeletons; includes `Makefile.target` for target binary build rules.

## Risks

Toolchain/BTF probing is fragile across cross-builds; missing vmlinux BTF stops skeleton generation; generated local `libbpf` and `bpftool` directories must be cleaned; architecture include hacks can mask header problems.

## Test and Build Signals

Build signals include successful `verify_target_bpf`, generated `vmlinux.h`, `.bpf.o`, `.skel.h`, and linked loader binaries. Failures usually appear as missing LLVM BPF target, BTF, libelf/zlib, or kernel headers.
