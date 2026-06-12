# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/log_buf.c

## Purpose
Verifies libbpf and syscall log-buffer behavior for object load, program load, and BTF load paths. It checks when logs should be empty, routed to per-program buffers, routed to object buffers, or emitted through the libbpf print callback.

## Important APIs/data structures
Uses `test_log_buf.skel.h`, custom `libbpf_print_cb`, `bpf_program__set_log_buf`, `bpf_program__set_log_level`, `bpf_prog_load`, `bpf_btf_load`, and `btf__new_empty`. Large 1 MiB buffers hold object, good-program, bad-program, and libbpf logs.

## Control flow
`obj_load_log_buf()` runs two rounds: first with object and per-program buffers, expecting failed load logs in the bad program buffer; second with object logging disabled so failure logs appear in the libbpf callback. `bpf_prog_load_log_buf()` loads raw good and bad instruction arrays under different log levels. `bpf_btf_load_log_buf()` loads valid and invalid BTF with varying log levels.

## Dependencies
Depends on libbpf logging semantics, kernel verifier log contents, BTF load support, and the `test_log_buf` BPF object.

## Integration points
This file is a regression suite for userspace/kernel logging contracts used by libbpf APIs and raw BPF syscalls.

## Risks
The test asserts exact or substring log contents, including verifier messages and BTF diagnostics. Kernel or libbpf log wording changes can cause failures even when behavior remains correct.

## Test/build signals
Passing signals include expected load failures where intended, non-overflowing libbpf print capture, empty logs when log level is zero for successful loads, and expected diagnostic substrings for bad programs/BTF.
