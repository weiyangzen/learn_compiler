# Research: sources/linux/tools/testing/selftests/rcutorture/bin/srcu_lockdep.sh

## Purpose
This file drives a matrix of short SRCU lockdep rcutorture runs and validates that expected lockdep successes and failures match the encoded boot parameters.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `usage`, `RCUTORTURE`.

## Control Flow
Loops through encoded SRCU lockdep parameter combinations, invokes kvm.sh for each short SRCU-P scenario, moves logs into result directories, checks CONFIG_PROVE_LOCKING and expected pass/fail polarity, then returns nonzero if any expectation mismatches.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `kvm.sh`, `ip`, `ss`, `make`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
