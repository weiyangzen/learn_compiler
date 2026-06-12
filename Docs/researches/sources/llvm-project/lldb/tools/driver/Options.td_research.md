# Research: sources/llvm-project/lldb/tools/driver/Options.td

## Purpose

`Options.td` is the TableGen source for the `lldb` driver option parser and help text.

## Important APIs and Data Structures

- Defines flag/separate/joined/remaining-args helpers and option groups for attaching, scripting, REPL, and commands.
- Options include attach by name/PID, wait-for, Python/script interpreter info, script language, REPL modes, init-file controls, batch, source/one-line commands, version/help, core, editor, color control, file, arch, and `--` remaining args.
- Aliases map short options such as `-p`, `-n`, `-o`, `-s`, `-v`, `-h`, `-c`, `-f`, and `-a` to long forms.

## Control Flow

CMake TableGen converts this file into `Options.inc`; `Driver.cpp` includes that generated table to construct `LLDBOptTable`, parse argv, and print help. Ordered command options are later consumed through filtered option iteration.

## Dependencies

Depends on `llvm/Option/OptParser.td` and LLVM TableGen option parser backends.

## Integration Points

Forms the contract between CLI documentation/help and `Driver::ProcessArgs`. The file comments state it must stay in sync with `docs/man/lldb.rst`.

## Risks

Changing aliases or option IDs without updating `Driver.cpp` parsing breaks behavior. Remaining-args handling is important for distinguishing debugger options from inferior arguments. Help text drift from the man page can mislead users.

## Test and Build Signals

Build signals include regenerated `Options.inc` and a compiling `Driver.cpp`. Runtime signals include correct help output, accepted aliases, missing-argument diagnostics, unknown-option handling, and correct `--` forwarding.
