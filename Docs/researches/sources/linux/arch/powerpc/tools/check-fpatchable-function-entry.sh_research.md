# Research: sources/linux/arch/powerpc/tools/check-fpatchable-function-entry.sh

## Purpose
This script probes whether the current compiler supports `-fpatchable-function-entry=2` correctly for ppc64 ELFv2 and whether it emits the specific patchable-entry artifacts powerpc expects for ftrace or live patch style instrumentation.

## Important APIs/data structures
- Shell behavior:
  - `set -e` aborts on first failure.
- Compiler invocation pattern:
  - `$* -m64 -mabi=elfv2 -S -x c -O2 -fpatchable-function-entry=2`
- Validation steps:
  - `grep -q "__patchable_function_entries"` checks section emission.
  - `awk ... /\.localentry.*nop.*\n[[:space:]]*nop/` plus `grep -q "func:"` checks for two NOPs after the local entry point.

## Control flow
- Compiles a trivial function and requires the generated assembly to mention `__patchable_function_entries`.
- Compiles a load-return function and requires the resulting assembly to show the expected NOP placement after `.localentry`.
- Exits `0` only if both checks pass.

## Dependencies
- Requires a compiler command passed as script arguments.
- Uses `grep` and `awk`.
- Assumes target is ppc64 ELFv2 even if the compiler defaults differently, so it forces `-m64 -mabi=elfv2`.

## Integration points
- Intended for Kconfig/Kbuild compiler capability checks.
- Closely related to `ftrace-gen-ool-stubs.sh`, which later counts patchable function entry relocations in built objects.

## Risks
- The script is intentionally target-specific; using it on non-ppc64 or non-ELFv2 toolchains would produce misleading failures.
- It validates output text patterns rather than semantic behavior, so compiler syntax changes could break the probe without changing capability.

## Test/build signals
- Pass signal: exit status `0`.
- Fail signal: nonzero exit when either the section or the post-localentry NOP pattern is missing.
