# Research: sources/linux/tools/testing/selftests/bpf/cap_helpers.h

## Purpose
Declares capability helper APIs and provides fallback capability numbers.

## Important APIs/data structures
Defines fallback `CAP_PERFMON` and `CAP_BPF` values and declares `cap_enable_effective()` and `cap_disable_effective()`.

## Control flow
Header only; implementation lives in `cap_helpers.c`.

## Dependencies
Includes Linux types, Linux capability definitions, and errno.

## Integration points
Used by tests needing scoped capability manipulation.

## Risks
Fallback numbers must match kernel ABI; they are guarded so system headers take precedence.

## Test/build signals
Compile success on systems with and without newer capability header definitions.
