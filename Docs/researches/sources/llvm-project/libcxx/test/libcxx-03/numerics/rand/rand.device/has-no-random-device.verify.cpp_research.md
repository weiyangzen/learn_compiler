# Research: sources/llvm-project/libcxx/test/libcxx-03/numerics/rand/rand.device/has-no-random-device.verify.cpp

## Purpose
This file negative compile-test that `std::random_device` is unavailable when libc++ is built without random-device support. It belongs to the numeric library internals portion of the requested subset.

Source intent cues:
- Make sure that std::random_device is not available in namespace std:: when
- libc++ is built without support for random device.

## Important APIs/Data Structures
- standard API references: `std::random_device`.
- local functions/helpers: `f`.
- expected diagnostics: `no type named 'random_device' in namespace 'std'`.

Observed includes:
- `random`

## Control Flow
The file is intentionally ill-formed in specific spots. Clang verify comments attach expected diagnostics to the declarations or calls under test, so control flow is the compiler diagnostic path rather than runtime execution.

## Dependencies
Included headers/local helpers: `random`.
Lit directives and feature gates: `// REQUIRES: no-random-device`.

## Integration Points
Integrates with the libc++ lit verify pipeline for numeric library internals; it protects compile-time contracts and diagnostic guarantees.

## Risks
- expected diagnostic text can become stale when libc++ or Clang wording changes.
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a verify test: success means compilation emits the expected diagnostics and no unexpected diagnostics. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- // REQUIRES: no-random-device
