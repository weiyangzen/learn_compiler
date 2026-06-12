# Research: sources/linux/tools/testing/selftests/bpf/progs/test_verify_pkcs7_sig.c

## Purpose
`sources/linux/tools/testing/selftests/bpf/progs/test_verify_pkcs7_sig.c` tests BPF helper or kfunc integration for PKCS#7 signature verification and data buffer handling. It belongs to the Linux BPF selftest program corpus and is meant to be compiled as eBPF or included by adjacent eBPF sources rather than run as ordinary user-space code.

## Important APIs and Data Structures
- entry sections `bpf` (`lsm.s/bpf`).
- maps `data_input` (BPF_MAP_TYPE_ARRAY).
- types `data`, `bpf_attr`, `bpf_key`.
- helpers/subprograms `BPF_PROG`.
- globals `monitored_pid`, `user_keyring_serial`, `system_keyring_id`, `_license`.
- macros/constants `MAX_DATA_SIZE`, `MAX_SIG_SIZE`.

## Control Flow
The executable BPF entry points are `bpf` in `lsm.s/bpf`. The section program performs bounded field access and records result state through globals or maps for the selftest harness. Helper calls are part of the observable behavior and are expected to be guarded with verifier-friendly bounds checks and error checks where applicable.

## Dependencies
This file depends on kernel/libbpf/system headers `errno.h`, `bpf/bpf_helpers.h`, `bpf/bpf_tracing.h`, `err.h`; local selftest headers `vmlinux.h`, `bpf_kfuncs.h`; BPF helpers or kfunc-style calls `bpf_copy_from_user`, `bpf_dynptr_from_mem`, `bpf_get_current_pid_tgid`, `bpf_key_put`, `bpf_lookup_system_key`, `bpf_lookup_user_key`, `bpf_map_lookup_elem`, `bpf_probe_read_kernel`, `bpf_verify_pkcs7_signature`.

## Integration Points
libbpf discovers the executable `SEC()` sections and attaches them to the matching hook types shown above; user-space selftests can prepopulate, read, or pin the declared maps to drive assertions; global variables provide a skeleton-visible result channel for assertions.

## Risks
Dynptr slices and reads require exact size and offset checks or verifier rejection/runtime mismatch is expected.

## Test and Build Signals
build should emit executable BPF sections for 1 attach target(s); runtime signal is observed through user-space selftest assertions over globals, maps, return codes, attach success, or packet effects; the object declares a GPL license section for helpers that require GPL-compatible programs.
