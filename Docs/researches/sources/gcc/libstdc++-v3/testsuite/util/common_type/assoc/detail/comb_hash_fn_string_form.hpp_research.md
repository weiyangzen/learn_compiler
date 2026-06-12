# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/comb_hash_fn_string_form.hpp

## Purpose
This helper converts associative-container combined hash/range-hash policy types into stable short names and XML descriptions for benchmark output.

## Important APIs/Data Structures
- Primary template `comb_hash_fn_string_form<Comb_Hash_Fn>` delegates to `Comb_Hash_Fn::name()` and `Comb_Hash_Fn::desc()`.
- Specializations map `direct_mask_range_hashing_t_` to `"mask_"` and `direct_mod_range_hashing_t_` to `"mod_"`.
- `desc()` emits XML using `make_xml_tag`.

## Control Flow
- Pure compile-time dispatch through template specialization.
- Callers request `name()` or `desc()`, and the correct specialization formats the policy metadata.

## Dependencies
- Includes `<string>`, `<common_type/assoc/template_policy.hpp>`, and `<io/xml.hpp>`.

## Integration Points
- Used by higher-level `ds_string_form` builders for hash-table descriptors.
- The returned strings become part of performance-report IDs and XML payloads.

## Risks
- New comb-hash policy wrappers must either provide `name()`/`desc()` or receive a specialization here.
- String stability matters because report consumers may depend on the existing naming scheme.

## Test/Build Signals
- No standalone tests exist in this file.
- Breakage appears as compile failures or malformed names/descriptions in performance XML output.
