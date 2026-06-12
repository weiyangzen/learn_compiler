# Research: sources/linux/tools/testing/selftests/rcutorture/bin/parse-console.sh

## Purpose
This file checks a rcutorture VM console log for success/failure markers, bad version sequencing, kernel warnings, bugs, stalls, lockdep output, and optional ftrace extraction.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `TORTURE_SUITE`.

## Control Flow
Runs top-level initialization, invokes local helper functions or callbacks, checks return codes, and reports through shell exit status or kselftest macros.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `parse-console.sh`, `console-badness.sh`, `ss`, `qemu`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
