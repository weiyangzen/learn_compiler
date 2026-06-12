# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/verifier_log.c

## Purpose
Validates verifier and BTF log-buffer behavior for fixed and rolling logs, including truncation, `-ENOSPC`, unused-buffer preservation, and `log_true_size` reporting.

## Important APIs/Data Structures
Uses `test_log_buf` skeleton, global `logs` buffers, raw `struct bpf_insn` pointers, `bpf_prog_load_opts`, `bpf_btf_load_opts`, `bpf_prog_load`, `bpf_btf_load`, and libbpf BTF construction APIs such as `btf__new_empty` and `btf__add_int`.

## Control Flow
`test_verifier_log()` runs good and bad program cases at log levels 1 and 2, then good and bad BTF cases. Program subtests load a selected skeleton program, establish a reference log, sweep buffer lengths in rolling and fixed modes, and compare contents. BTF subtests build minimal BTF, optionally corrupt its integer size, and run the same log-size checks.

## Dependencies
Depends on `test_progs.h`, `bpf/btf.h`, `test_log_buf.skel.h`, and kernel support for `BPF_LOG_FIXED` and `log_true_size`.

## Integration Points
Integrates libbpf skeleton inspection with raw program load APIs and BTF load APIs, exercising kernel verifier log plumbing directly.

## Risks
Expected logs must be deterministic enough for prefix/suffix comparisons. Log text, verifier stats formatting, or BTF validation output changes can break content checks even when semantics are unchanged.

## Test/Build Signals
Success requires expected load success/failure, exact `-ENOSPC` behavior for short buffers, matching fixed prefixes and rolling suffixes, untouched unused buffer tails, and equal nonzero true-size reports across fixed, rolling, and NULL-buffer queries.
