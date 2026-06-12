# Research: sources/linux/tools/testing/selftests/rcutorture/bin/kvm-test-1-run.sh

## Purpose
This file builds or reuses one rcutorture kernel for a selected config fragment, assembles qemu and boot arguments, launches the VM unless build-only mode is set, and parses build and console output into the scenario result directory.

## Important APIs/Data Structures
- Local functions, macros, targets, or structures: `config_override_param`, `TORTURE_ALLOTED_CPUS`, `TORTURE_KCONFIG_ARG`, `TORTURE_QEMU_MEM`, `CONFIGFRAG`.

## Control Flow
Validates the scenario result directory, merges CFcommon/config/command-line Kconfig fragments, builds or reuses a kernel, signals build readiness through build.wait/build.ready files, constructs qemu CPU/network/append arguments, writes bare-metal and qemu-cmd reproducer files, then runs qemu and parses console output.

## Dependencies
- rcutorture `functions.sh` helpers.
- external/helper commands `kvm-test-1-run.sh`, `kvm-build.sh`, `parse-build.sh`, `parse-console.sh`, `configNR_CPUS.sh`, `config_override.sh`, `ip`, `modprobe`, `make`, `qemu`.

## Integration Points
- rcutorture result directories under `tools/testing/selftests/rcutorture/res`, CONFIGFRAG suites, qemu command files, and kvm recheck/parsing tools.

## Risks
- shell parsing is sensitive to whitespace, quoting, privileges, and missing external commands.
- long-running qemu/kernel builds can leave partial result directories; success depends on architecture-specific helper detection and expected console strings.

## Test/Build Signals
- exit status, result log summaries, Make.out/console.log diagnostics, and files such as `builtkernel`, `qemu-cmd`, `Warnings`, `*.diags`.
