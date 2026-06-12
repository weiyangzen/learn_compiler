# Research: sources/linux/tools/testing/selftests/bpf/btf_helpers.h

## Purpose
Declares BTF dump and validation helpers for selftests.

## Important APIs/data structures
Declares raw dump, raw validation, and C dump functions, plus the `VALIDATE_RAW_BTF` variadic macro.

## Control flow
Header only; `VALIDATE_RAW_BTF` packages expected strings into a temporary array and passes type count to `btf_validate_raw()`.

## Dependencies
Includes stdio and libbpf BTF declarations.

## Integration points
Used by tests that need concise expected-BTF assertions.

## Risks
The macro uses compound literals and expected string ordering must match BTF type ids exactly.

## Test/build signals
Compile success and matching expected BTF strings are the primary signals.
