# Research: sources/linux/tools/perf/builtin-kallsyms.c

## Purpose

`builtin-kallsyms.c` implements `perf kallsyms`, a small command that looks up symbol names in the running kernel and loaded modules using `/proc/kallsyms` and perf's machine/symbol model.

## Important APIs and Data Structures

- `cmd_kallsyms()` parses options, initializes symbol configuration, and requires at least one symbol name.
- `__cmd_kallsyms()` creates a host `perf_env`, loads a kallsyms-backed `struct machine`, and resolves every requested name.
- `machine__new_kallsyms()` reads kernel symbols into a machine.
- `machine__find_kernel_symbol_by_name()` returns a `struct symbol` and its `struct map`.
- Output uses `map__dso()`, `dso__short_name()`, `dso__long_name()`, and `map__unmap_ip()` to print mapped and original address ranges.

## Control Flow

`cmd_kallsyms()` parses `--verbose`, validates that at least one symbol was supplied, enables vmlinux path probing when no explicit vmlinux was configured, initializes symbols, and delegates to `__cmd_kallsyms()`.

`__cmd_kallsyms()` initializes a `perf_env`, stores the command line in it, constructs a host machine from kallsyms, and then loops over each symbol argument. Missing symbols print `<name>: not found`; found symbols print the symbol name, DSO short and long names, unmapped address range, and internal symbol start/end range. Cleanup deletes the machine and exits the perf environment.

## Dependencies

This file depends on perf symbol infrastructure: `env.h`, `machine.h`, `map.h`, `dso.h`, `symbol.h`, `debug.h`, and parse-options. It relies on access to `/proc/kallsyms` through `machine__new_kallsyms()` and on the global `symbol_conf`.

## Integration Points

The command exercises the same kernel symbol loading and mapping model used by reporting commands, but without reading perf.data. It can be used as a diagnostic for whether perf can resolve live kernel/module symbols and whether kallsyms access is available in the current environment.

## Risks

Symbol lookup depends on permissions and kernel kallsyms restrictions; failure to read `/proc/kallsyms` aborts the command. Address printing depends on correct map unmapping for modules and kernel DSOs. The command only performs name lookup, so duplicate names or aliases follow the behavior of `machine__find_kernel_symbol_by_name()`.

## Test and Build Signals

Build signals include successful compilation with symbol, machine, map, DSO, and env support. Functional signals include resolving known kernel symbols, reporting unknown names without aborting the whole request, honoring verbose mode, and returning an error when kallsyms cannot be read or symbol initialization fails.
