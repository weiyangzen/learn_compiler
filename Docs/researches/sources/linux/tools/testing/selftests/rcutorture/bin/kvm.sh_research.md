# Research: sources/linux/tools/testing/selftests/rcutorture/bin/kvm.sh

## Purpose
This file is the main rcutorture KVM scenario scheduler; it parses user options, expands CFLIST/config repetitions, bin-packs scenarios by CPU demand, emits an execution script, and runs batches of kvm-test-1-run.sh jobs.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `usage`, `TORTURE_ALLOTED_CPUS`, `TORTURE_BOOTARGS`, `TORTURE_KCONFIG_ARG`, `TORTURE_QEMU_MEM`, `TORTURE_SUITE`, `CONFIGFRAG`, `RCUTORTURE`, `TORTURE_RESDIR`.

## Control Flow
Parses options into TORTURE_* environment, creates/locks the result tree, expands configs and repeat factors, computes CPU needs, greedily packs scenarios into batches, emits a temporary shell script, then either prints dry-run views or executes the generated batches and stores batch/scenario metadata.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `kvm.sh`, `kvm-test-1-run.sh`, `mktestid.sh`, `mkinitrd.sh`, `jitterstart.sh`, `jitterstop.sh`, `configNR_CPUS.sh`, `ip`, `ss`, `make`, `qemu`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
