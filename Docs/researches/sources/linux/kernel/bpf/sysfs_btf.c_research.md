# Research: sources/linux/kernel/bpf/sysfs_btf.c

## Purpose

`sysfs_btf.c` exposes the built-in kernel BTF blob through sysfs as `/sys/kernel/btf/vmlinux`. It bridges the linker-provided `__start_BTF` and `__stop_BTF` symbols into a read-only binary sysfs attribute and supports mapping the BTF data directly into userspace when the BTF section is page-aligned.

## Important APIs/Data Structures

- `extern char __start_BTF[]` and `__stop_BTF[]` are the linker-generated bounds of the kernel BTF section.
- `bin_attr_btf_vmlinux` is a `struct bin_attribute` with name `vmlinux`, mode `0444`, `.read = sysfs_bin_attr_simple_read`, and `.mmap = btf_sysfs_vmlinux_mmap`.
- `btf_kobj` is the exported kobject used as the `/sys/kernel/btf` directory.
- `btf_sysfs_vmlinux_mmap()` validates and maps the BTF physical pages with `remap_pfn_range()`.
- `btf_vmlinux_init()` initializes attribute size/private pointer and creates the sysfs kobject/file.

## Control Flow

Initialization runs through `subsys_initcall(btf_vmlinux_init)`. The init function stores `__start_BTF` in `bin_attr_btf_vmlinux.private`, computes `size = __stop_BTF - __start_BTF`, and exits silently when the kernel has no embedded BTF. Otherwise it creates `kernel_kobj/btf` and registers the binary `vmlinux` file.

Reads use the generic `sysfs_bin_attr_simple_read` helper. Mmap requests go through `btf_sysfs_vmlinux_mmap()`, which checks that the attribute still points at `__start_BTF`, that the BTF symbol physical address is page-aligned, that callers map from offset zero, that the VMA is not writable, executable, or may-share, and that the requested mapping does not exceed the BTF page count. It then marks the VMA `VM_DONTDUMP`, clears may-exec/may-write, and maps the kernel BTF pages into the user VMA.

## Dependencies

The file depends on sysfs/kobject infrastructure, memory-management helpers, and BTF section symbols produced by the kernel link process. It uses `__pa_symbol()`, `PAGE_ALIGN()`, `vm_flags_mod()`, and `remap_pfn_range()` for the mmap path, so architecture support for symbol physical addresses and page remapping matters.

## Integration Points

The output is consumed by eBPF tooling and introspection paths that load `/sys/kernel/btf/vmlinux`. The global `btf_kobj` can be shared by other BTF sysfs publishers. The initcall timing makes the BTF directory available during subsystem initialization, before many late BPF facilities are registered.

## Risks

The mmap path intentionally rejects unaligned BTF storage; if linker placement changes and `__start_BTF` is not page-aligned, reads still work but mmap fails with `-EINVAL`. Incorrect VMA flag handling would risk writable or executable mappings of kernel metadata. The code creates the kobject before `sysfs_create_bin_file()` and does not unwind it on file creation failure in this file, so initialization failure can leave a kobject allocation for the boot lifetime.

## Test/Build Signals

Build signals are direct: the file requires kernel BTF symbols and sysfs support. Runtime signals are the existence and nonzero size of `/sys/kernel/btf/vmlinux`, successful binary reads, and mmap behavior that accepts read-only offset-zero mappings while rejecting writable, executable, nonzero-offset, and oversize mappings. A zero-size BTF section should result in no sysfs file and a successful no-op init.
