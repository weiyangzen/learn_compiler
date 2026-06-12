# Research: sources/linux/tools/tracing/rtla/src/rtla.c

## Purpose
This file is the top-level RTLA command dispatcher. It handles direct alias invocation and `rtla COMMAND ...` invocation for `osnoise`, `hwnoise`, and `timerlat`.

## Important APIs/Data Structures
Key functions are `rtla_usage()`, `run_command()`, and `main()`. It depends on command entry points declared through `osnoise.h` and `timerlat.h`.

## Control Flow
`main()` first calls `run_command(argc, argv, 0)` so symlink/alias names like `osnoise`, `hwnoise`, or `timerlat` can dispatch directly. If no alias matches, it validates arguments, handles `-h`/`--help`, and dispatches from `argv[1]`. Unknown or missing commands print usage and exit with failure.

## Dependencies
It depends on libc getopt/string/stdio/stdlib and RTLA mode entry points. The install rules in `Makefile.rtla` create symlinks that rely on this alias behavior.

## Integration Points
This is the user-facing integration point for all RTLA modes. `osnoise_main()`, `hwnoise_main()`, and `timerlat_main()` generally do not return because they call `run_tool()` or exit after usage.

## Risks
The alias check compares `argv[0]` literally to command names; if invoked through a path such as `/usr/bin/osnoise`, this depends on how `argv[0]` is presented. Unknown commands all fall through to generic usage without suggestions.

## Test/Build Signals
Signals include `rtla --help`, `rtla osnoise --help`, `rtla hwnoise`, `rtla timerlat --help`, and invoking installed symlinks `osnoise`, `hwnoise`, and `timerlat` directly.
