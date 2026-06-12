# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/module_fentry_shadow.c

## Purpose
Verifies fentry attachment resolution when a function name exists both in vmlinux and in `bpf_testmod`. It ensures trampolines are created for distinct addresses rather than incorrectly shadowed symbols.

## Important APIs/data structures
Uses raw `bpf_prog_load` with `BPF_PROG_TYPE_TRACING`, `BPF_TRACE_FENTRY`, vmlinux BTF, module BTF lookup through `bpf_btf_get_next_id`, `bpf_btf_get_fd_by_id`, `btf_get_from_fd`, and `bpf_link_create`.

## Control flow
The test skips without `env.has_testmod`, loads vmlinux BTF, finds the BTF fd for module `bpf_testmod`, builds a module BTF object, finds `bpf_fentry_shadow_test` in both BTFs, then loads and attaches two trivial fentry programs: one to vmlinux BTF and one to module BTF. It finally runs one program and closes all fds.

## Dependencies
Requires `bpf_testmod`, vmlinux and module BTF, tracing program support, and fentry attach support.

## Integration points
Targets symbol resolution and trampoline allocation across vmlinux/module BTF namespaces.

## Risks
BTF object iteration can race with unload; ENOENT is tolerated while scanning. Failure to load `bpf_testmod` or expose the shadow symbol causes skip/failure depending on environment setup.

## Test/build signals
A pass requires both BTF IDs found, both tracing programs loaded, both fentry links created, and `bpf_prog_test_run_opts` succeeding.
