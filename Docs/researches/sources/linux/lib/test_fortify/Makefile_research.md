# Research: sources/linux/lib/test_fortify/Makefile

## Purpose
- Defines the Kbuild rules that compile every fortify overflow test source, capture per-case logs, and concatenate them into `test_fortify.log`.

## Important APIs/Data Structures
- `ccflags-y := $(call cc-disable-warning,fortify-source)` suppresses compiler fortify-source warnings unrelated to the kernel fortify checks under test.
- `cmd_test_fortify` invokes `test_fortify.sh` with the source, output log, `nm`, compiler, C flags, and `-DKBUILD_EXTRA_WARN1`.
- `logs` derives one `.log` target for each `*-*.c` fortify case.
- `always-y += test_fortify.log` forces the aggregate log to be generated.

## Control Flow
- For each matching C file, Kbuild runs the shell harness instead of producing a normal linked object.
- The aggregate rule concatenates all individual logs into `$(obj)/test_fortify.log`.
- KASAN sanitization is enabled because some architectures otherwise define `__NO_FORTIFY` when address sanitizer flags are absent.

## Dependencies
- Depends on `test_fortify.sh`, the C compiler, `NM`, Kbuild command tracking, and the set of `*-*.c` files in the directory.
- Uses Kbuild helpers `if_changed_dep`, `if_changed`, `real-prereqs`, and `cc-disable-warning`.

## Integration Points
- Integrates fortify negative tests into the normal kernel build by making log files build products.
- The `test_fortify.log` aggregate gives selftest or build-log consumers a single artifact to inspect.

## Risks
- The wildcard intentionally picks files named with a dash; new cases without that naming pattern will not run.
- If architecture/compiler flags disable fortify expansion, cases may falsely appear to pass or fail depending on unresolved-symbol behavior.

## Test/Build Signals
- Expected build signal is generation of one `.log` per test source and a concatenated `test_fortify.log`.
- Any `warning: unsafe ... lacked ...` line in the generated log indicates a failed fortify detection case.
