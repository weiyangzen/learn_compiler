# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_module.c

## Purpose
Verifies module BTF can be loaded for `bpf_testmod` and used to find a symbol type by name.

## Important APIs/data structures
Uses `btf__load_vmlinux_btf`, `btf__load_module_btf`, `btf__find_by_name_kind`, and `struct btf`. Constants name the module `bpf_testmod` and symbol `bpf_testmod_test_read`.

## Control flow
`test_btf_module()` loads vmlinux BTF, loads module BTF using vmlinux as base, searches for the function symbol, asserts it exists, and frees both BTF objects.

## Dependencies
Depends on `env.has_testmod`-style test environment support being available externally, `bpf_testmod` being loaded, and module BTF existing in sysfs.

## Integration points
Exercises split/module BTF loading on top of vmlinux BTF, which is the same model used for resolving kernel module CO-RE and BTF metadata.

## Risks
The test is environment-sensitive: missing test module, missing module BTF, or symbol renaming will fail it. It has minimal fallback logic.

## Test/build signals
Successful vmlinux and module BTF loads plus a positive function-kind lookup are the main pass signals.
