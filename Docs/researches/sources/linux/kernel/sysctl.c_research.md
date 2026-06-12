# Research: sources/linux/kernel/sysctl.c

## Purpose
`sysctl.c` implements generic proc sysctl handlers for string, integer, unsigned integer, boolean, unsigned long, large bitmap, and static-key values. It also registers a small base `kernel` sysctl table for common constants and sysctl write-mode behavior.

## Important APIs/data structures
- Exported constants: `sysctl_vals[]` and `sysctl_long_vals[]`.
- Write-mode enum values: `SYSCTL_WRITES_LEGACY`, `SYSCTL_WRITES_WARN`, and `SYSCTL_WRITES_STRICT`.
- Parsing/formatting helpers: `_proc_do_string()`, `proc_get_long()`, `proc_put_long()`, `proc_put_char()`, `proc_skip_spaces()`, and `strtoul_lenient()`.
- Conversion helpers: `proc_uint_*`, `proc_int_*`, `proc_douintvec_conv()`, and `proc_dointvec_conv()`.
- Public handlers: `proc_dostring()`, `proc_dobool()`, `proc_dointvec()`, `proc_douintvec()`, `proc_dointvec_minmax()`, `proc_douintvec_minmax()`, `proc_dou8vec_minmax()`, `proc_doulongvec_minmax()`, `proc_do_large_bitmap()`, and `proc_do_static_key()`.
- `sysctl_subsys_table[]` registers `kernel/sysctl_writes_strict`, `ngroups_max`, `cap_last_cap`, and optional architecture unaligned settings.

## Control flow
Read handlers convert kernel values to ASCII and advance `lenp` and `ppos`. Write handlers enforce first-position rules, copy or parse bounded input, validate signs and ranges, and update kernel storage with `WRITE_ONCE()` where appropriate. Numeric vector handlers share parsing loops and conversion callbacks. Large bitmap writes parse comma and range syntax into a temporary bitmap, then replace or OR into the target depending on file position.

## Dependencies
The file depends on `CONFIG_SYSCTL`, `CONFIG_PROC_SYSCTL`, procfs, bitmap helpers, capabilities, static keys, user access semantics, and internal integer parsing from `../lib/kstrtox.h`.

## Integration points
Kernel sysctl tables across the tree reference these handlers in `struct ctl_table.proc_handler`. `sysctl_init_bases()` registers the base kernel table. `proc_do_static_key()` integrates sysctl writes with jump-label static keys and requires `CAP_SYS_ADMIN` for mutation.

## Risks
Parsing and position semantics are compatibility sensitive. Numeric handlers must reject overflows and preserve state on invalid writes. Array support is intentionally restricted for some unsigned handlers. The local source contains duplicate lines in comments and in `do_proc_dointvec()` and `do_proc_doulongvec_minmax()`; the duplicated `if (conv(...)) {` is a likely syntax/build problem in this local tree.

## Test/build signals
`sysctl-test.c` provides focused KUnit coverage for `proc_dointvec()`. Compile behavior changes with `CONFIG_PROC_SYSCTL`; when disabled, handlers return `-ENOSYS` stubs but exported symbols remain. Runtime signals include one-time warnings for nonzero-position writes in warn mode and errno results from invalid parsing.
