# Research: sources/linux/kernel/printk/index.c

## Purpose
`index.c` exposes a userspace-readable debugfs index of compiled-in printk format strings. It lets tooling inspect printk callsite metadata, log levels, continuation flags, source locations, functions, and escaped format strings for vmlinux and loadable modules.

## Important APIs/Data Structures
- `extern struct pi_entry *__start_printk_index[]` and `__stop_printk_index[]` delimit vmlinux printk index entries supplied by linker sections.
- `pi_get_entry(const struct module *mod, loff_t pos)` selects either module index entries or vmlinux entries.
- `pi_start()`, `pi_next()`, `pi_show()`, and `pi_stop()` implement `seq_file` iteration.
- `dfs_index_sops` and `DEFINE_SEQ_ATTRIBUTE(dfs_index)` create the file operation set for debugfs files.
- `pi_create_file()` and `pi_remove_file()` add or remove per-module debugfs files.
- `pi_module_notify()` tracks module load and unload when `CONFIG_MODULES` is enabled.

## Control Flow
`pi_init()` runs as a `postcore_initcall`, creates `debugfs/printk/index`, registers the module notifier if modules are enabled, and creates the `vmlinux` file. Opening an index file uses seq-file iteration. The first position emits a header line; later positions fetch `pi_entry` records and format them. `pi_show()` derives display level and flags from either the explicit `entry->level` or from prefixes embedded in `entry->fmt`, escapes prefix and format text, and prints one line per valid format. Module state notifications create files when modules are coming and remove them when modules are going.

## Dependencies
- Depends on debugfs, seq-file helpers, module notifier infrastructure, and printk index section metadata.
- Calls `printk_parse_prefix()` from `printk.c` via `internal.h`.
- Uses `struct pi_entry` from printk public/internal indexing definitions outside this file.
- Uses `CONFIG_MODULES` to include module-specific paths.

## Integration Points
- Generated printk index sections from the wider build feed this file through linker symbols and module fields.
- Userspace reads the files under debugfs to consume printk format metadata.
- Module load/unload events update the debugfs index dynamically for module-specific printk formats.

## Risks
- Debugfs creation failures are not checked, so missing debugfs support or allocation failures can silently omit the interface.
- The output format is a tooling contract; changing escaping, headers, or field order can break consumers.
- `pi_show()` skips entries with a null `fmt`, so malformed index data is silently hidden.
- Correct continuation display depends on `printk_parse_prefix()` matching the runtime printk parser.

## Test/Build Signals
- With `CONFIG_PRINTK_INDEX=y`, a booted kernel with debugfs mounted should expose `printk/index/vmlinux`.
- With `CONFIG_MODULES=y`, loading a module with printk index entries should create a matching debugfs file and unloading it should remove the file.
- Reading an index file should begin with `# <level/flags> filename:line function "format"` and escape quotes and backslashes in format text.
