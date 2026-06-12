# Research: sources/linux/tools/sched_ext/include/scx/compat.h

## Purpose
This userspace compatibility header handles sched_ext kernel and libbpf version differences while opening, loading, and attaching BPF scheduler skeletons. It also reads enum values and struct feature presence from vmlinux BTF.

## Important APIs/Data Structures
It maintains weak global `__COMPAT_vmlinux_btf` and defines `__COMPAT_load_vmlinux_btf()`, `__COMPAT_read_enum()`, `__COMPAT_has_ksym()`, `__COMPAT_struct_has_field()`, `scx_hotplug_seq()`, `SCX_OPS_OPEN()`, `SCX_OPS_LOAD()`, and `SCX_OPS_ATTACH()`.

## Control Flow
`SCX_OPS_OPEN()` verifies required `sched_ext_ops` fields, opens a skeleton, records hotplug sequence, initializes enum rodata, and clears unsupported optional ops fields. `SCX_OPS_LOAD()` sizes UEI dump storage, loads the skeleton, and associates non-struct_ops programs with the scheduler map when libbpf supports it. `SCX_OPS_ATTACH()` disables autoattach where needed, attaches the skeleton, then attaches the struct_ops map explicitly.

## Dependencies
It depends on libbpf, BTF APIs, filesystem access to `/sys/kernel/sched_ext/hotplug_seq`, generated skeleton naming conventions, and `SCX_BUG` from `common.h`.

## Integration Points
All userspace scheduler loaders use these macros. The header bridges kernel sched_ext ABI discovery, enum rodata initialization, UEI sizing, libbpf skeleton lifecycle, and struct_ops attach.

## Risks
BTF lookup failures are fatal through `SCX_BUG_ON()`. Optional ops are silently nulled after warnings, which can change scheduler behavior on older kernels. Hotplug sequence parsing assumes a simple numeric sysfs file.

## Test/Build Signals
Successful loader startup reaches open/load/attach without `SCX_BUG` exits. Warnings about unsupported optional ops signal kernel feature mismatches.
