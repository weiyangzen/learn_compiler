# Research: sources/linux/drivers/hid/bpf/progs/Makefile

## Purpose

This Makefile builds the HID-BPF example/fixup programs in this directory. It generates `vmlinux.h` from BTF, builds libbpf and bpftool as needed, compiles every `*.bpf.c` into a BPF object, strips debug symbols from outputs, and provides a clean target.

## Important APIs/Data Structures

- `SOURCES = $(wildcard *.bpf.c)` discovers all HID-BPF source files in the directory.
- `TARGETS = $(SOURCES:.bpf.c=.bpf.o)` maps each source to its BPF object.
- Tool variables `CLANG`, `LLC`, `LLVM_STRIP`, and `BPFTOOL` allow overrides.
- `VMLINUX_BTF_PATHS` and `VMLINUX_BTF` select a kernel BTF source from build outputs, local `vmlinux`, `/sys/kernel/btf/vmlinux`, or `/boot/vmlinux-$(uname -r)`.
- Output variables isolate generated bpftool/libbpf artifacts under `.output`.

## Control Flow

- The default `all` target builds every `.bpf.o`.
- Each `%.bpf.o` depends on its source, `vmlinux.h`, and libbpf; it invokes clang with `--target=bpf`, `-O2`, local include paths, `-Wall`, and `-Werror`, then strips debug info.
- `vmlinux.h` is generated with `bpftool btf dump` unless `VMLINUX_H` is supplied, in which case it is copied.
- `$(BPFOBJ)` builds libbpf and installs headers into the local output directory.
- `$(DEFAULT_BPFTOOL)` builds bootstrap bpftool, with different libbpf bootstrap handling when `CROSS_COMPILE` is set.
- `clean` removes `.output` and generated BPF object files.

## Dependencies

- Requires clang/LLVM tools capable of BPF target compilation.
- Requires kernel BTF or a preprovided `VMLINUX_H`.
- Uses the Linux tree's `tools/lib/bpf` and `tools/bpf/bpftool` directories relative to `drivers/hid/bpf/progs`.
- Depends on GNU make features, shell `wildcard`, and the Linux tools build system.

## Integration Points

- Provides the local build path for all HID-BPF programs in this directory, including the device-specific fixups researched in this group.
- Generated `vmlinux.h` supplies kernel type definitions included by every `.bpf.c`.
- Installed libbpf headers provide BPF helper declarations and include dependencies.
- Tool overrides allow integration with kernel build directories, cross compilation, or externally generated `vmlinux.h`.

## Risks

- If no BTF source is found, parsing stops immediately with a `Cannot find a vmlinux` make error.
- `SOURCES` builds every `.bpf.c`; a warning in any program fails the whole build because of `-Werror`.
- The `vmlinux.h` target has an order-only dependency on `$(INCLUDE_DIR)`, but the visible variable in this Makefile is `INCLUDES`; correctness may depend on make tolerating an empty order-only prerequisite.
- Host bpftool/libbpf bootstrap behavior differs under `CROSS_COMPILE`, so cross-build environments need explicit validation.

## Test/Build Signals

- Build signal: `make` should create `.bpf.o` files for all sources and populate `.output/bpftool` plus `.output/libbpf`.
- Override signal: setting `VMLINUX_H` should copy that file instead of invoking bpftool BTF dump.
- Failure signal: missing kernel BTF, clang BPF target support, or Linux tools dependencies fails before or during object generation.
- Clean signal: `make clean` removes generated objects and `.output` while leaving source files untouched.
