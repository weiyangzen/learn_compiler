# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/btf_dedup_split.c

## Purpose

`btf_dedup_split.c` is a focused BPF selftest for libbpf split-BTF deduplication. It constructs base and split `struct btf` objects in memory, deliberately duplicates types across the base/split boundary, runs `btf__dedup()`, and verifies that type IDs are collapsed or preserved correctly.

The file also checks a real module split-BTF case by parsing `/sys/kernel/btf/bpf_testmod` against vmlinux BTF and confirming that selected module function prototype parameters ultimately resolve to base kernel types.

## Important APIs and Data Structures

- `struct btf *`: libbpf's mutable BTF object used for both base BTF and split BTF.
- `btf__new_empty()` and `btf__new_empty_split()`: create standalone base BTF and split BTF linked to a base object.
- BTF construction APIs: `btf__set_pointer_size()`, `btf__add_int()`, `btf__add_ptr()`, `btf__add_struct()`, `btf__add_field()`, and `btf__add_fwd()` build the test type graphs.
- Validation APIs/macros: `VALIDATE_RAW_BTF()`, `ASSERT_OK_PTR()`, `ASSERT_OK()`, `ASSERT_EQ()`, `ASSERT_STREQ()`, `ASSERT_GE()`, `ASSERT_GT()`, and `ASSERT_LT()` verify raw type dumps, C dumps, object creation, and ID relationships.
- Dedup and dump APIs: `btf__dedup()` performs type deduplication, and `btf_type_c_dump()` verifies C rendering before and after dedup in the simple split case.
- Module BTF APIs: `btf__load_vmlinux_btf()`, `btf__parse_split()`, `btf__find_by_name_kind()`, `btf__type_by_id()`, `btf_params()`, `btf_vlen()`, and type predicates such as `btf_is_func_proto()`, `btf_is_mod()`, `btf_is_ptr()`, and `btf_is_typedef()`.
- `mod_funcs[]`: names of module functions whose prototypes are checked for base-type references: `bpf_testmod_test_write`, `bpf_kfunc_call_test3`, and `bpf_kfunc_call_test_pass_ctx`.

## Control flow

`test_btf_dedup_split()` is the entry point. It starts five subtests: `split_simple`, `split_struct_duped`, `split_fwd_resolve`, `split_dup_struct_in_cu`, and `split_module`.

`test_split_simple()` creates a base BTF with `int`, pointer-to-int, and `struct s1`. It then creates split BTF, verifies pointer-size inheritance and access to base strings/types, adds duplicated `int` and `struct s1` plus a new `struct s2`, validates the raw and C dumps before dedup, runs `btf__dedup()`, and checks that duplicate split types now reference the base types.

`test_split_fwd_resolve()` creates base structs with self and cross references, plus an unrelated `struct s3`. The split BTF adds a duplicated `int`, a duplicate recursive `struct s1`, forward declarations for `s2` and `s3`, and pointers to those declarations. After dedup, it verifies that duplicate concrete types are removed and a remaining pointer resolves to the correct base `struct s3`.

`test_split_struct_duped()` covers the case where the base has `struct s1` pointing through a forward `struct s2`, while split BTF introduces a different concrete `struct s2`, a duplicated `struct s1`, and a `struct s3` referencing a forward `s2`. Dedup is expected to keep necessary split-only types, remove duplicated scalar data, and remap pointers/fields to the surviving IDs.

`btf_add_dup_struct_in_cu()` is a shared fixture builder. It adds `int`, a named `struct s`, and two identical anonymous structs. `test_split_dup_struct_in_cu()` first dedups these duplicates in base BTF, then adds the same pattern to split BTF and checks that dedup collapses the split duplicates back to the already-deduped base shape.

`test_split_module()` loads vmlinux BTF, records its type count as the base boundary, parses `bpf_testmod` split BTF against it, finds selected module `FUNC` types, follows each function's prototype parameters through modifiers, pointers, and typedefs, and asserts that the final concrete type ID is below the base type count.

## Dependencies

This file depends on the BPF selftest framework through `<test_progs.h>`, libbpf BTF APIs through `<bpf/btf.h>`, and local `btf_helpers.h` for raw BTF validation and C-dump support.

Runtime dependencies include libbpf support for mutable BTF construction, split BTF, type C dumping, and deduplication. The module subtest additionally depends on kernel vmlinux BTF being available and `bpf_testmod` exposing split BTF at `/sys/kernel/btf/bpf_testmod`.

## Integration points

- libbpf BTF builder: all synthetic cases construct BTF through public libbpf add-type APIs rather than raw byte arrays.
- libbpf dedup engine: each synthetic subtest validates how `btf__dedup()` handles split BTF references, duplicate concrete types, forward declarations, anonymous structs, and recursive graphs.
- BTF dump helpers: `VALIDATE_RAW_BTF()` provides exact type-list assertions, while `btf_type_c_dump()` confirms user-facing C rendering in `test_split_simple()`.
- Kernel/module BTF: `test_split_module()` checks integration between vmlinux base BTF and a real split module BTF file generated for BPF selftests.
- Selftest runner: `test_btf_dedup_split()` contributes named subtests to `test_progs` under the BPF selftest suite.

## Risks

- Exact raw type ID expectations are brittle. Small libbpf dedup ordering changes can require careful updates even if the semantic graph is still valid.
- The synthetic tests assume a 64-bit pointer size by calling `btf__set_pointer_size(btf, 8)`. Removing or changing this would alter C dumps and pointer-layout assumptions.
- Forward-resolution cases are sensitive to the distinction between base and split type IDs. Incorrect ID remapping can produce valid-looking type graphs that point to split duplicates instead of base types.
- Anonymous duplicate struct handling can regress if dedup treats anonymous types too aggressively or too conservatively across compilation-unit and split-BTF boundaries.
- `test_split_module()` depends on external kernel/test-module state. Missing vmlinux BTF, missing `bpf_testmod`, unsupported resilient split BTF generation, or changed test-module function names can cause skips or failures unrelated to synthetic libbpf logic.
- The module check resolves through modifiers, pointers, and typedefs, then only asserts the final concrete ID is in base BTF. It does not validate the full expected parameter type names or every intermediate reference shape.

## Test and Build Signals

- Build signal: the file should compile with the BPF selftest suite and link against libbpf features for split BTF, BTF type construction, deduplication, raw validation, and C dumping.
- Synthetic runtime signal: `test_progs -t btf_dedup_split` should pass `split_simple`, `split_struct_duped`, `split_fwd_resolve`, and `split_dup_struct_in_cu` with all `VALIDATE_RAW_BTF()` expectations matching before and after `btf__dedup()`.
- C dump signal: `split_simple` should show duplicate `struct s1___2` before dedup and a single base-backed `struct s1` reference after dedup.
- Base/split ID signal: after dedup, duplicate split `int` and duplicate split structs should be removed or remapped, while genuinely split-only structs remain above the base type range.
- Module runtime signal: `split_module` should load vmlinux BTF, parse `/sys/kernel/btf/bpf_testmod`, find the listed module functions at IDs greater than or equal to the base type count, and resolve each parameter's concrete target to an ID below the base type count.
- Environment signal: failures in the module subtest should be triaged separately from synthetic cases because they can reflect missing `bpf_testmod`, unavailable `/sys/kernel/btf`, or differences in generated module BTF.
