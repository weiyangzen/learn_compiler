# Research: sources/linux/tools/perf/arch/arm64/tests/cpuid-match.c

## Purpose
Tests ARM64 CPUID string matching semantics used by perf header/metadata handling.

## Important APIs/Data Structures
- `test__cpuid_match()` invokes `strcmp_cpuid_str()` with expected matching and non-matching MIDR strings.

## Control Flow
The test checks normalization of leading zeros, uppercase hex, equal revision/part, newer revision matching older requirement, and rejection of older or different CPUs. Any unexpected result returns `-1`; success returns `0`.

## Dependencies
Depends on perf test framework, `arch-tests.h`, and `util/header.h` for `strcmp_cpuid_str()`.

## Integration Points
Registered as `suite__cpuid_match` in ARM64 `arch-tests.c`.

## Risks
The test encodes CPUID ordering policy; changes to matching semantics must update these cases deliberately. Comments and return expectations are the source of truth here.

## Test/Build Signals
Passing `perf test` CPUID suite validates string comparison behavior. Any failed case returns `-1` without extra diagnostic detail.
