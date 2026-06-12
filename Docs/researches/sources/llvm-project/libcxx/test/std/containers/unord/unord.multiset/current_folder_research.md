# Folder Research: sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset

Derived from accepted per-file research for learn_compiler subset B.

- direct_file_count: 56
- recursive_file_count: 100
- direct_child_folder_count: 2

## Direct Files
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/allocator_mismatch.verify.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/bucket.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/bucket_count.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/bucket_size.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/clear.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/contains.transparent.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/count.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/count.transparent.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/emplace.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/emplace_hint.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/empty.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/empty.verify.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/eq.different_hash.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/eq.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/equal_range.transparent.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/equal_range_const.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/equal_range_non_const.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/erase_const_iter.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/erase_if.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/erase_key.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/erase_range.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/extract_iterator.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/extract_key.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/find.transparent.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/find_const.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/find_non_const.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/get_allocator.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/hash_function.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/incomplete.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_const_lvalue.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_emplace_allocator_requirements.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_hint_const_lvalue.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_hint_rvalue.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_init.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_iter_iter.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_node_type.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_node_type_hint.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_range.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/insert_rvalue.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/iterator_concept_conformance.compile.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/iterators.compile.fail.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/iterators.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/key_eq.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/load_factor.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/local_iterators.compile.fail.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/local_iterators.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/max_bucket_count.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/max_load_factor.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/max_size.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/merge.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/range_concept_conformance.compile.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/rehash.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/reserve.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/size.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/swap_member.pass.cpp
- sources/llvm-project/libcxx/test/std/containers/unord/unord.multiset/types.pass.cpp

## Child Folders
- unord.multiset.cnstr
- unord.multiset.swap
