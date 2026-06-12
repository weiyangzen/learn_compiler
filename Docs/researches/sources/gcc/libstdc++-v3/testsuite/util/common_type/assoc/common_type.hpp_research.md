# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/common_type.hpp

## Purpose
This header is the main type-factory for PBDS associative-container tests. It builds typelists of hash, ranged-hash, list-update, tree, and trie container instantiations used by performance and regression drivers.

## Important APIs/Data Structures
- `hash_common_types<Key, Data, Hash_Fn, Eq_Fn, _Alloc>` builds PBDS `cc_hash_table` and `gp_hash_table` typelists from policy typelists.
- `ranged_hash_common_types<Key, Data, Comb_Hash_Fn_TL, Comb_Probe_Fn_TL, Eq_Fn, _Alloc>` builds containers whose hash/probe functions expose `notify_resized`.
- `lu_common_types<Key, Data, Eq_Fn, _Alloc>` builds list-update container variants.
- `tree_common_types<Key, Data, Cmp_Fn, Node_Update, _Alloc>` and `trie_common_types<Key, Data, _ATraits, Tag, Node_Update, _Alloc>` generate tree/trie families.
- Internal helpers such as `no_access_generic_cc_hash_table_t`, `access_generic_gp_hash_table_t`, and the resize-policy selectors convert typelists into actual container types.

## Control Flow
- There is no runtime logic; the file is compile-time meta-programming.
- Each outer struct first defines policy building blocks, then transforms policy typelists into concrete PBDS container typelists.
- Public outputs are typedefs like `performance_tl`, `regression_tl`, and `performance_min_tl`.

## Dependencies
- Includes `<ext/pb_ds/detail/type_utils.hpp>`, `<common_type/assoc/template_policy.hpp>`, and `<ext/pb_ds/assoc_container.hpp>`.
- Relies heavily on `__gnu_cxx::typelist` operations such as `createN`, `transform`, `append`, `flatten`, and `at_index`.

## Integration Points
- This header is the backbone for many PBDS tests under `util/performance` and `util/common_type`.
- String-form helpers and performance harnesses consume the container families produced here.

## Risks
- Because the exported typelists encode specific policy combinations, adding or removing one can silently change benchmark and regression coverage across the testsuite.
- The meta-programming is brittle to PBDS API changes such as renamed member typedefs or altered template parameter order.

## Test/Build Signals
- There is no standalone test body here; correctness is signaled by downstream tests successfully instantiating the produced typelists.
- Compile errors in dependent PBDS tests often trace back to these typedef pipelines.
