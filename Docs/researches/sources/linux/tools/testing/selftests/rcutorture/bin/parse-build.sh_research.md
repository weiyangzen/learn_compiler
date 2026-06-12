# Research: sources/linux/tools/testing/selftests/rcutorture/bin/parse-build.sh

## Purpose
This file checks an rcutorture kernel build log for missing compilation, compiler errors, and RCU-specific warnings that should fail the scenario.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: no public API; behavior is expressed by top-level script or build directives

## Control Flow
Runs top-level initialization, invokes local helper functions or callbacks, checks return codes, and reports through shell exit status or kselftest macros.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `parse-build.sh`, `ss`, `make`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
