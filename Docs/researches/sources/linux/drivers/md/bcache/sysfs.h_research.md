# Research: sources/linux/drivers/md/bcache/sysfs.h

## Purpose
`sysfs.h` provides the macro framework used by bcache sysfs implementations. It reduces repetitive kobject type, show/store wrapper, attribute, printing, and parsing boilerplate for `sysfs.c` and related bcache code.

## Important APIs/data structures
Key macros include `KTYPE(type)`, `SHOW(fn)`, `STORE(fn)`, `SHOW_LOCKED(fn)`, `STORE_LOCKED(fn)`, `read_attribute()`, `write_attribute()`, `rw_attribute()`, `sysfs_printf()`, `sysfs_print()`, `sysfs_hprint()`, `sysfs_strtoul()`, `sysfs_strtoul_bool()`, `sysfs_strtoul_clamp()`, `strtoul_or_return()`, `strtoi_h_or_return()`, and `sysfs_hatoi()`.

There are no standalone structs in this header; it generates `struct kobj_type`, `struct sysfs_ops`, and `struct attribute` declarations in users of the macros.

## Control flow
`SHOW()` and `STORE()` create kernel sysfs callback signatures. The locked variants wrap corresponding `__name_show()` or `__name_store()` functions with `bch_register_lock`, which serializes operations that inspect or mutate bcache registration state. Attribute macros create static `struct attribute` objects named `sysfs_<name>`. The print macros compare the active `attr` pointer against generated attributes and return formatted output immediately when matched. The parse macros similarly match an attribute, parse the input buffer, update a target variable, and return either an error or the original write size.

## Dependencies
The header assumes callers have `attr`, `buf`, and sometimes `size` variables in scope with sysfs callback semantics. It depends on `bch_register_lock`, `bch_hprint()`, `strtoi_h()`, `kstrtoul()`, `strtoul_safe()`, `strtoul_safe_clamp()`, `sysfs_emit()`, and standard kernel type compatibility builtins.

## Integration points
`sysfs.c` uses this header to define all bcache ktypes and attributes for cached devices, flash volumes, cache sets, internal cache-set views, and cache devices. The human-number parsing helpers connect sysfs writes to bcache utility parsing in `util.c`. The locked variants integrate sysfs access with the registration and teardown serialization implemented in `super.c`.

## Risks
These are control-flow macros with implicit variable names, so misuse can produce confusing compile errors or unexpected early returns. `sysfs_print()` chooses a format string using type compatibility; unsupported types fall back to integer formatting. `sysfs_hprint()` appends with `strcat()` after `bch_hprint()`, so callers must provide a normal sysfs-sized buffer. The locked wrappers depend on the callee name convention exactly matching `__<fn>_show` or `__<fn>_store`.

## Test/build signals
The main build signal is successful compilation of `sysfs.c`, because macro misuse usually fails at compile time. Runtime signals are correct formatting and parsing of bcache sysfs files, especially clamped numeric writes, boolean writes, human-readable sizes, and locked show/store paths that interact with registration state.
