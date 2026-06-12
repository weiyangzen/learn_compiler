# Research: sources/linux/arch/powerpc/tools/gcc-check-mprofile-kernel.sh

## Purpose
This compiler probe verifies that `-mprofile-kernel` is supported for ppc64 ELFv2 and that the `notrace` attribute correctly suppresses inserted `_mcount` calls.

## Important APIs/data structures
- Forced compiler mode:
  - `-m64 -mabi=elfv2 -S -x c -O2 -p -mprofile-kernel`
- Validation checks:
  - first compile must contain `_mcount`
  - second compile, with `#include <linux/compiler.h>` and `notrace int func()`, must not contain `_mcount`

## Control flow
- Aborts on errors with `set -e`.
- Compiles a trivial function and greps for `_mcount`.
- Compiles a `notrace` function and fails if `_mcount` still appears.
- Returns success only when instrumentation exists generally but is suppressed for `notrace`.

## Dependencies
- Compiler passed via `$*`
- `grep`
- Linux compiler header availability for the second test

## Integration points
- Used by build configuration logic to gate profiling/tracing options that rely on `-mprofile-kernel`.
- Encodes the minimum correctness bar for the compiler, not just flag presence.

## Risks
- Like the patchable-entry probe, this is architecture- and ABI-specific.
- Pattern matching on emitted assembly can break on compiler output format changes.

## Test/build signals
- Pass signal: exit `0`.
- Fail signal: nonzero exit if `_mcount` is missing from normal codegen or present in `notrace` codegen.
