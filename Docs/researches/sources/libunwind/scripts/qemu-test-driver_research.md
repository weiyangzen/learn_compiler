# Research: sources/libunwind/scripts/qemu-test-driver

## Purpose
This shell script adapts the Automake `test-driver` pattern to run a test binary under `qemu-<arch>-static`, making cross-architecture test execution look like a normal harness run.

## Important APIs/Data Structures
- `usage_error()` and `print_usage()` implement the small command-line interface.
- Mandatory options include `--test-name`, `--log-file`, `--trs-file`, and the added `--qemu-arch` selector.
- The script writes Automake-compatible `.log` and `.trs` outputs and interprets special exit statuses such as 77 (skip) and 99 (hard error).

## Control Flow
The driver parses options, validates required arguments, configures optional colored output, installs signal traps that clean up partial logs, constructs `qemu-$arch-static`, runs the test under that emulator, normalizes exit status 99 when hard errors are disabled, then writes console status, log output, and `.trs` metadata in the format the harness expects.

## Dependencies
- Depends on `/bin/sh`, a matching `qemu-<arch>-static` binary, and Automake test-harness conventions for `.log` and `.trs` files.
- Uses shell builtins plus ordinary redirection and `printf`/`echo`.
- Locally defined functions or helpers include: `usage_error`.

## Integration Points
- This is a test-only integration point: it lets libunwind test programs be executed under user-mode QEMU while preserving harness result semantics.
- Its status categories line up with Automake expectations, so higher-level test aggregation can stay unchanged.

## Risks
- The script assumes a specific QEMU binary naming convention and does not probe for availability before execution.
- Exit-status interpretation is intentionally policy-heavy, so downstream users need to understand the special treatment of 77 and 99.
- Verbose printing shows the constructed command text but execution still relies on shell word splitting of the remaining positional arguments.
- The listed source is 156 lines long, so review effort should be scaled to a relatively moderate implementation surface.

## Test/Build Signals
This file is itself a test harness artifact. A useful signal is successful generation of both `.log` and `.trs` files with the same result category the Automake harness would expect from a native run.
