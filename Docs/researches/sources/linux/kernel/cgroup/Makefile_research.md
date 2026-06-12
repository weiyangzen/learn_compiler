# Research: sources/linux/kernel/cgroup/Makefile

## Purpose

This Makefile selects the cgroup core and optional controller objects for the kernel build. It establishes the always-built cgroup implementation pieces and conditionally includes controller-specific or debug sources according to Kconfig symbols.

## Important APIs and Data Structures

The file defines build targets rather than C APIs. Important entries are:

- `obj-y := cgroup.o rstat.o namespace.o cgroup-v1.o freezer.o` for always-built cgroup core, rstat, namespace, v1 compatibility, and freezer infrastructure objects.
- `obj-$(CONFIG_CGROUP_FREEZER) += legacy_freezer.o`
- `obj-$(CONFIG_CGROUP_PIDS) += pids.o`
- `obj-$(CONFIG_CGROUP_RDMA) += rdma.o`
- `obj-$(CONFIG_CPUSETS) += cpuset.o`
- `obj-$(CONFIG_CPUSETS_V1) += cpuset-v1.o`
- `obj-$(CONFIG_CGROUP_MISC) += misc.o`
- `obj-$(CONFIG_CGROUP_DMEM) += dmem.o`
- `obj-$(CONFIG_CGROUP_DEBUG) += debug.o`

These assignments are the data structure that kbuild consumes to form built-in objects for this directory.

## Control Flow

There is no runtime control flow. Build-time flow is controlled by kbuild expansion of `obj-y` and `obj-$(CONFIG_...)`. Always-built objects are compiled into the cgroup directory target, while conditional objects are included only when their corresponding Kconfig value expands to `y`.

Because `cgroup-v1.o` is in `obj-y`, legacy cgroup v1 support code is compiled whenever this directory is built, even though runtime availability and mount behavior are further controlled inside the C code by options and boot parameters.

## Dependencies

The Makefile depends on kbuild syntax and Kconfig symbols such as `CONFIG_CGROUP_FREEZER`, `CONFIG_CGROUP_PIDS`, `CONFIG_CGROUP_RDMA`, `CONFIG_CPUSETS`, `CONFIG_CPUSETS_V1`, `CONFIG_CGROUP_MISC`, `CONFIG_CGROUP_DMEM`, and `CONFIG_CGROUP_DEBUG`.

It assumes the named `.c` sources exist in the same directory and can be compiled into the corresponding `.o` files.

## Integration Points

The file is the build integration point for `sources/linux/kernel/cgroup/cgroup-v1.c` and the other cgroup implementation files. It also connects optional controllers to their Kconfig switches, which determines which subsystem symbols are available to the core cgroup code.

For the allowed file set, the key integration is that `cgroup-v1.o` and `cgroup.o` are built together, allowing the declarations in `cgroup-internal.h` to bind v1-specific functions to the cgroup core.

## Risks

- Removing an always-built object can break internal symbol references even when a feature appears optional at runtime.
- Adding a controller object without the correct `CONFIG_` guard may compile code for disabled features or create unresolved dependencies.
- `CONFIG_CPUSETS` and `CONFIG_CPUSETS_V1` are separate gates; mixing them up would alter v1/v2 cpuset build behavior.
- The Makefile gives no local signal for source-level dependencies, so missing declarations usually surface later as compile or link failures.

## Test and Build Signals

- The primary signal is successful kbuild compilation and linking of the cgroup directory with multiple Kconfig matrices.
- Useful build configurations include a minimal cgroup build, all listed optional controllers enabled, debug enabled, and cpuset enabled with and without v1 cpuset support.
- Link failures involving cgroup core, v1 functions, or optional controller symbols usually indicate a mismatch between this Makefile and the declarations or definitions in the C sources.
