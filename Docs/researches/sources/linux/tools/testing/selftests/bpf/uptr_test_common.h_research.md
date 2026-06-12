# Research: sources/linux/tools/testing/selftests/bpf/uptr_test_common.h

## Purpose
`uptr_test_common.h` defines shared struct layouts and marker macros for BPF user-pointer (`__uptr`) tests. It lets user-space and BPF code agree on nested user pointer and kernel pointer map value formats.

## Important APIs/data structures
Constants include `MAGIC_VALUE` and `PAGE_SIZE`. In BPF builds it declares dummy pointers to avoid forward BTF type generation; outside BPF it defines `__uptr` and `__kptr` as empty markers. Structures include `user_data`, `nested_udata`, `value_type`, `value_lock_type`, `large_data`, `large_uptr`, `empty_data`, `empty_uptr`, and `kstruct_uptr`.

## Control flow
The header has no executable logic. It conditionally changes declarations depending on `__BPF__`.

## Dependencies
It assumes BPF builds provide `__u8`, `struct bpf_spin_lock`, and kernel type names such as `struct cgroup`. Non-BPF builds use empty marker macros so ordinary C can compile the shared layouts.

## Integration points
User pointer tests include this header in both BPF programs and user-space harnesses to share map value layouts, nested pointer shapes, and large/empty pointee cases.

## Risks
The marker macros are semantic only in BPF/BTF contexts; user-space cannot enforce pointer address-space constraints. Struct layout changes affect BPF map ABI and BTF expectations. The dummy global declarations under `__BPF__` can affect BTF output if moved or removed.

## Test/build signals
Build success in both BPF and user-space modes validates conditional definitions. Runtime validation is indirect through uptr tests that read/write these structures and compare `MAGIC_VALUE` or result fields.
