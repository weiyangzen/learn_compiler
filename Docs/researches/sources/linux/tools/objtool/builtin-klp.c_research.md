# Research: sources/linux/tools/objtool/builtin-klp.c

## Purpose

`builtin-klp.c` implements the `objtool klp` subcommand dispatcher for livepatch-specific operations. It routes supported subcommands to their implementation functions and prints usage for missing or unknown subcommands.

## Important APIs and Data Structures

- `struct subcmd` holds a subcommand name, description, and function pointer.
- `subcmds[]` registers `diff` and `post-link`.
- `cmd_klp()` is the public dispatcher.
- `cmd_klp_usage()` prints usage and exits.

## Control Flow

`cmd_klp()` drops the leading `klp` argument, requires a subcommand, scans `subcmds[]` for a name match, and calls the corresponding handler with the remaining argc/argv. Missing or unknown commands call `cmd_klp_usage()`, which prints all registered subcommands and exits with failure.

## Dependencies

This file depends on generic objtool builtin declarations, livepatch headers for `cmd_klp_diff()` and `cmd_klp_post_link()`, standard string matching, and stderr output.

## Integration Points

The top-level objtool command can call `cmd_klp()` to enter livepatch tooling. Actual diffing and post-link behavior lives in separate KLP files; this file only performs dispatch.

## Risks

Usage exits immediately, so callers cannot recover from bad KLP subcommands. The dispatcher performs exact string matches only. Adding a subcommand requires updating `subcmds[]` and ensuring the target handler accepts the shifted argv convention.

## Test and Build Signals

Signals include `objtool klp` printing usage with both subcommands, unknown subcommands printing usage, and valid `diff` or `post-link` invocations reaching their handlers.
