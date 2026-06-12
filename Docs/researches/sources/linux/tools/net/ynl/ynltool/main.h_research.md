# Research: sources/linux/tools/net/ynl/ynltool/main.h

## Purpose

`main.h` shares common command-line helpers, globals, and subcommand prototypes across `ynltool` source files.

## Important APIs and Data Structures

It defines argument macros `NEXT_ARG`, `NEXT_ARGP`, `BAD_ARG`, `GET_ARG`, and `REQ_ARGS`, the `HELP_SPEC_OPTIONS` text, extern globals for output mode, `struct cmd`, dispatcher prototype `cmd_select()`, utility prototypes, and subcommand entry points `do_page_pool()` and `do_qstats()`.

## Control Flow

The macros mutate `argc` and `argv` in-place and call `usage()` or report errors when arguments are missing. Subcommands use the common `struct cmd` table plus `cmd_select()` pattern.

## Dependencies

The header includes standard boolean, I/O, allocation, errno, and string headers, and `json_writer.h`. It also enables `_GNU_SOURCE` if not already defined.

## Integration Points

All `ynltool` implementation files include this header to share JSON mode state, error printing, and command dispatch conventions.

## Risks

The macros have side effects and assume local variables named `argc` and `argv`, so misuse is easy. `GET_ARG()` is terse and can be confusing. Shared globals make output mode process-wide.

## Test and Build Signals

Signals include warning-free compilation with `-Werror`, correct argument validation in subcommands, and consistent help/error formatting across `ynltool`.
