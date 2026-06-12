# Research: sources/gcc/libiberty/pex-msdos.c

## Purpose
This file is intended to provide a generic MSDOS backend for libiberty’s `pex` subsystem in environments without real pipes or robust process APIs. It models open files as remembered filenames, writes arguments to a temporary response file, invokes `system`, and caches returned statuses for later `pex_wait` calls.

## Important APIs/data structures
- `struct pex_msdos` stores three remembered filenames and a dynamically grown status array.
- `funcs` advertises the backend hook table for `pex-common.c`.
- `pex_init` should allocate `struct pex_msdos` and attach it to `obj->sysdep`.
- `pex_msdos_open`, `pex_msdos_fdindex`, `pex_msdos_close`, `pex_msdos_exec_child`, `pex_msdos_wait`, and `pex_msdos_cleanup` are the intended backend operations.

## Control flow
The designed flow is: disable pipes, allocate backend state, return synthetic file-descriptor IDs for remembered filenames, compose a command line that references a generated `.gp` response file plus `<`/`>` redirections, write escaped arguments into that file, run `system`, cache the status, and later return the cached status from `pex_msdos_wait`. Cleanup should free remembered filenames and the status array.

## Dependencies
The file depends on `pex-common.h`, `safe-ctype.h`, `process.h`, `concat`, `xstrdup`, `XNEW`, `XNEWVEC`, `XRESIZEVEC`, `system`, `fopen`, `putc`, and standard libc allocation and errno facilities.

## Integration points
It is meant to satisfy the same `pex_funcs` contract used by `pex-common.c`, `pex_one`, and `pexecute`, but for generic MSDOS targets.

## Risks
This source currently shows multiple internal inconsistencies that look build-breaking or at least heavily bit-rotted: `pex_init_common` is called with `funcs` instead of `&funcs`; `ret->files` and `ret->statuses` are accessed on `struct pex_obj` instead of the allocated `struct pex_msdos`; `fdinex`/`fdindex` mismatch; `pe_msdos_fdindex` is misspelled; `obj->temp_base` disagrees with `pex_obj.tempbase`; `program` and `PEXEXECUTE_SEARCH` are used instead of `executable` and `PEX_SEARCH`; cleanup references `msdos` instead of `ms`. Beyond those defects, stderr redirection is explicitly unsupported and the file ignores the binary-text distinction.

## Test/build signals
There is no self-test, and the strongest signal is negative: the visible identifier mismatches suggest this backend likely does not compile or has not tracked interface renames. Any build that includes it should be treated as suspect until verified directly on the relevant target.
