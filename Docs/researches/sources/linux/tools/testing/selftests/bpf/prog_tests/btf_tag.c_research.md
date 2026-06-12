# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_tag.c

## Purpose
Tests BTF declaration tags and type tags, including verifier behavior for `__user` and percpu tags in vmlinux and module BTF.

## Important APIs/data structures
Uses skeletons `test_btf_decl_tag`, `btf_type_tag`, `btf_type_tag_user`, and `btf_type_tag_percpu`; BTF APIs `btf__load_vmlinux_btf`, `btf__load_module_btf`, `btf__find_by_name_kind`; and `bpf_program__set_autoload`.

## Control flow
Basic subtests load tag skeletons and skip when compiler support is absent. Tag-user and percpu subtests load vmlinux/module BTF as needed, selectively disable programs, load skeletons, and assert expected verifier success or failure.

## Dependencies
Depends on compiler-emitted tag BTF, `bpf_testmod`, vmlinux/module BTF containing `user` type tags, and skeleton-generated program names.

## Integration points
Connects BTF tag metadata to verifier validation for kernel pointer address spaces and percpu access rules.

## Risks
Many paths are skip-prone because tags require kernel, compiler, and test module support. Expected load failures are intentional and must not be mistaken for harness failures.

## Test/build signals
Pass signals include successful skeleton loads for supported tag features, explicit skips when unsupported, and `ASSERT_ERR` or `ASSERT_OK` matching each verifier expectation.
