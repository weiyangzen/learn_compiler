# Research: sources/linux/tools/testing/selftests/mm/mdwe_test.c

## Purpose
This kselftest validates Memory-Deny-Write-Execute prctl behavior. It checks flag validation, monotonicity of MDWE settings, inheritance across fork, executable mapping restrictions, `mprotect()` transitions, `MAP_FIXED`, and arm64 BTI compatibility.

## Important APIs/data structures
The main APIs are `prctl(PR_SET_MDWE)`, `prctl(PR_GET_MDWE)`, `mmap()`, `mprotect()`, `fork()`, and `waitpid()`. `FIXTURE_VARIANT(consecutive_prctl_flags)` describes first and second prctl flag combinations. `FIXTURE_VARIANT(mdwe)` describes stock, enabled, inherited, and non-inherited process states.

## Control flow
The `prctl_flags` test rejects invalid argument combinations. The consecutive-prctl fixture applies one MDWE state then verifies whether a second state transition succeeds or fails with `EPERM`. The `mdwe` fixture optionally enables MDWE and forks; individual tests then try executable mappings and protections and compare results against `executable_map_should_fail()`.

## Dependencies
It depends on Linux prctl MDWE UAPI constants, kselftest harness macros, and architecture-specific `PROT_BTI` support on arm64. Non-arm64 builds define `PROT_BTI` as zero and skip the BTI-specific assertion unless hardware support is visible.

## Integration points
This file integrates with the harness-based kselftest framework and exercises process security policy rather than mm state alone. The forked fixture intentionally exits from the parent with the child's status to let each variant run in the correct process context.

## Risks
Kernels without MDWE support will fail fixture setup rather than having an explicit whole-file support probe. Inheritance tests are sensitive to process state because prctl settings cannot be relaxed after being enabled. The arm64 BTI test is conditional on auxv hardware capability.

## Test/build signals
`TEST_HARNESS_MAIN` drives all fixture variants. Build requires current UAPI headers with `PR_SET_MDWE`, `PR_GET_MDWE`, and `PR_MDWE_*` constants. Runtime pass signals are harness expectations across all variants.
