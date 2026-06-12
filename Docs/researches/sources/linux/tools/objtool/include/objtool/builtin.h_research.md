# Research: sources/linux/tools/objtool/include/objtool/builtin.h

## Purpose

`builtin.h` declares objtool command-level options and entry points. It is the shared header for command parsing, the main check runner, backup support, and KLP subcommand dispatch.

## Important APIs and Data Structures

- `struct opts` stores action flags such as `orc`, `stackval`, `retpoline`, `rethunk`, `ibt`, `noinstr`, `mcount`, `static_call`, `uaccess`, and `sls`.
- The same struct stores operational options such as `dryrun`, `link`, `module`, `output`, `verbose`, `werror`, `wide`, `trace`, and `stats`.
- `extern struct opts opts` exposes the global option state.
- Declared entry points include `cmd_parse_options()`, `objtool_run()`, `make_backup()`, and `cmd_klp()`.

## Control Flow

This header has no runtime control flow. It defines the global option contract consumed throughout objtool after command-line parsing.

## Dependencies

It includes libsubcmd parse-options declarations and uses C boolean types through included headers in the build environment.

## Integration Points

`builtin-check.c` defines and fills `opts`. `check.c`, `disas.c`, `elf.c`, and architecture files read `opts` to decide which passes to run, which warnings to emit, how to format output, and whether to mutate objects. `builtin-klp.c` implements `cmd_klp()`.

## Risks

Because `opts` is global, option validation must happen before analysis code runs. Adding a new option requires coordinated updates to the struct, parser table, validation rules, and all consumers. Boolean action interactions can be subtle, especially for options requiring linked objects.

## Test and Build Signals

Signals include successful parsing and propagation of every option, correct rejection of invalid combinations, and predictable behavior of downstream passes when flags such as `--dry-run`, `--wide`, `--werror`, or `--module` are set.
