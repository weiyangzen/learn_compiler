# Research: sources/linux/tools/objtool/builtin-check.c

## Purpose

`builtin-check.c` implements the main objtool check command entry point. It parses command-line and environment options, validates option combinations, opens or copies object files, runs the core checker, writes modified ELF output, and creates backup files for reproducibility.

## Important APIs and Data Structures

- Global `struct opts opts` stores all selected objtool actions and options.
- `cmd_parse_options()` handles `OBJTOOL_ARGS`, `OBJTOOL_VERBOSE`, and CLI parsing.
- `opts_valid()` enforces required option relationships.
- `objtool_run()` is the top-level runner for check-style objtool actions.
- `make_backup()` and `copy_file()` support `.orig` backup output.
- `parse_dump()` and `parse_hacks()` parse option arguments for dump and hack modes.

## Control Flow

`objtool_run()` saves the original argv, parses options, validates them, records the object name, and routes `--dump=orc` directly to `orc_dump()`. If an output path is requested, it copies the input object and works on the copy. It opens the ELF, rejects linked objects that lack `--link`, calls `check()`, writes changed ELF data unless in dry-run mode, and closes the ELF.

Option validation rejects incompatible or incomplete combinations such as `--mnop` without `--mcount`, `--noinstr`/`--ibt`/`--unret` without `--link`, `--dump` combined with other actions, checksum support when not built in, and no-action invocations.

## Dependencies

The file depends on libsubcmd option parsing, POSIX file APIs, sendfile/stat/chmod for copying, objtool open/check/write APIs, and warning helpers.

## Integration Points

This is the bridge from the objtool executable to `check.c`, `elf.c`, and ORC dump support. The global `opts` object is read throughout decoding, validation, disassembly, ELF mutation, and arch-specific code.

## Risks

`OBJTOOL_ARGS` parsing splits only on spaces and mutates the environment string in place, so quoting is not supported. Failed copy paths can leak open descriptors on early returns. Since `opts` is global, later code assumes `opts_valid()` has eliminated unsupported action combinations.

## Test and Build Signals

Signals include expected command-line rejection messages for invalid option combinations, successful dry-run behavior without ELF writes, correct output-file copying before mutation, `--dump=orc` bypassing check passes, and `.orig` backup creation when warnings/errors occur with `--backup`.
