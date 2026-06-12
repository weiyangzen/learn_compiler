# Research: sources/linux/tools/perf/Makefile

## Purpose
Provides the user-facing wrapper Makefile for perf, delegating real work to `Makefile.perf` with a calculated parallel job count and normalized options.

## Important APIs/Data Structures
- `JOBS` auto-detects online CPU count unless supplied.
- `FULL_O` canonicalizes `O=` output directories.
- `SET_DEBUG` forwards command-line `DEBUG` only.
- `print_msg` and `make` macros standardize delegated invocation.
- Targets include `all`, `clean`, `build-test`, `build-test-tarball`, `check-headers`, and a catch-all `%`.

## Control Flow
The wrapper clears built-in suffix rules and unexports `MAKEFLAGS` to avoid leaking `-j`. Most targets print a build message and call `$(MAKE) -f Makefile.perf -j$(JOBS)`. `clean` forces `-j1`. If `clean` is combined with other goals, the other goals depend on `clean` first.

## Dependencies
Depends on GNU make, `getconf` or `/proc/cpuinfo` for job detection, and `Makefile.perf`/tests scripts.

## Integration Points
This is the normal entry point for `make -C tools/perf`. Non-standard builds can bypass it with `make -f Makefile.perf`.

## Risks
The wrapper intentionally filters environment make flags; users expecting inherited `MAKEFLAGS` may be surprised. `DEBUG` is accepted only from the command line.

## Test/Build Signals
The visible `BUILD: Doing 'make -jN' ...` line confirms wrapper use. `build-test` and `check-headers` provide higher-level validation targets.
