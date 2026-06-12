# Research: sources/linux/lib/dynamic_debug.c

## Purpose

`dynamic_debug.c` implements the kernel dynamic debug control plane: it collects `_ddebug` callsite descriptors, exposes runtime query interfaces, updates per-callsite flags, and emits enabled `pr_debug()`, `dev_dbg()`, netdev, and RDMA debug messages with optional prefixes.

## Important APIs and Data Structures

- `struct ddebug_table` groups `_ddebug` descriptors and class maps by module.
- `struct ddebug_query` carries parsed selectors for file, module, function, format, line range, and class.
- `struct flag_settings` carries the requested flag bits and mask for `+`, `-`, or `=` operations.
- `param_set_dyndbg_classes()`, `param_get_dyndbg_classes()`, and `param_ops_dyndbg_classes` integrate class-based module parameters.
- `__dynamic_pr_debug()`, `__dynamic_dev_dbg()`, `__dynamic_netdev_dbg()`, and `__dynamic_ibdev_dbg()` are the print backends.
- `ddebug_dyndbg_module_param_cb()` handles module-load `dyndbg` parameters.

## Control Flow

Initialization walks the linker-provided `__dyndbg` section, splits descriptors by module name, attaches matching class maps, registers module notifications, then reparses saved boot parameters for `dyndbg` queries. Later `fs_initcall` setup creates `dynamic_debug/control` in debugfs and procfs.

Writes to the control file are copied from userspace, split into semicolon or newline separated queries, tokenized, parsed into selectors plus flags, and applied under `ddebug_lock`. Matching callsites are filtered by module, class, file, function, format, and line range; flag changes also enable or disable jump-label static branches when present. Reads use a `seq_file` iterator over all tables and render callsites with flags and optional class names.

## Dependencies

The file depends on dynamic debug descriptor definitions, module notifiers, debugfs/procfs, seq files, kallsyms-style module metadata, jump labels, string parsing helpers, device/netdev/RDMA printing APIs, and linker section symbols for built-in descriptors and class maps.

## Integration Points

It is used by dynamic debug macros generated at callsites, module parameter parsing, boot command-line processing, debugfs/procfs userspace controls, and class maps declared by subsystems. Module load and unload callbacks add and remove per-module tables.

## Risks

Query parsing is strict about keyword/value pairing, quoting, and maximum word count. Class filtering intentionally avoids touching classed callsites unless a class is named, which can surprise broad queries. `ddebug_remove_module()` compares module-name pointers, so it relies on the same lifetime and pointer identity documented in `ddebug_add_module()`. Boot-time parsing may log noisy no-match diagnostics for modules that are not loaded yet. Jump-label state must remain synchronized with `_DPRINTK_FLAGS_PRINT`.

## Test and Build Signals

Build coverage needs `CONFIG_DYNAMIC_DEBUG` or core dynamic-debug support, with optional `CONFIG_JUMP_LABEL`, `CONFIG_MODULES`, `CONFIG_NET`, and InfiniBand paths. Runtime signals include boot `dyndbg=` queries, writes to `/proc/dynamic_debug/control` or debugfs control, module load/unload with `dyndbg` parameters, class parameter reads/writes, and confirming enabled callsites produce the requested prefixes.
