# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/log_fixup.c

## Purpose
Tests libbpf log fixups for load failures where libbpf patches verifier logs with higher-level diagnostics. Coverage includes bad CO-RE relocations, truncated logs, missing maps, and unresolved kfuncs.

## Important APIs/data structures
Uses `test_log_fixup.skel.h`, `bpf_program__set_autoload`, `bpf_program__set_log_buf`, `bpf_program__set_log_level`, and `bpf_map__set_autocreate`. `enum trunc_type` controls no, partial, and full truncation scenarios.

## Control flow
Each helper opens the skeleton, enables one faulty program, configures a log buffer, expects skeleton load failure, then checks for specific patched log substrings. `bad_core_relo()` also checks how much trailing verifier text survives under forced `BPF_LOG_FIXED` truncation. `test_log_fixup()` runs six named subtests.

## Dependencies
Depends on the generated BPF object carrying intentionally invalid CO-RE relocations, missing map/kfunc references, and libbpf support for patching diagnostic logs.

## Integration points
This is a libbpf diagnostics contract test, not a runtime program test. It ensures users get actionable error text from skeleton load failures.

## Risks
Highly sensitive to diagnostic wording and truncation sizes. Small verifier/libbpf log formatting changes can affect substring expectations.

## Test/build signals
A pass requires each bad load to fail and each log buffer to contain the expected libbpf-added message while respecting the configured truncation behavior.
