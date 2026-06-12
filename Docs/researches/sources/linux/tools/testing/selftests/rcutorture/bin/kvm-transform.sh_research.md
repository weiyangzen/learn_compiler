# Research: sources/linux/tools/testing/selftests/rcutorture/bin/kvm-transform.sh

## Purpose
This file rewrites a saved one-line rcutorture qemu command so a prior kernel/image command can be rerun with a different kernel image, console log, jitter directory, duration, or boot-argument overrides.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: no public API; behavior is expressed by top-level script or build directives

## Control Flow
Checks positional arguments, builds an awk program from replacement boot arguments, then streams stdin qemu-cmd lines through rewrites for comments, jitter commands, -serial, -kernel, and -append parameters.

## Dependencies
- external/helper commands `kvm.sh`, `jitterstart.sh`, `jitterstop.sh`, `ss`, `qemu`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
