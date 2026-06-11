# Research: sources/llvm-project/llvm/lib/Support/BLAKE3/blake3.c

Source group: `group-006380-356297037217`
Grouped report: `Docs/researches/groups/group-006380-356297037217_research.md`

## `sources/llvm-project/llvm/lib/Support/BLAKE3/blake3.c`
- Purpose: portable core BLAKE3 implementation, including chunk state, tree hashing, extendable-output finalization, keyed and derive-key modes, and stack-based subtree merging.
- Important symbols: chunk-state helpers (`chunk_state_init`, `chunk_state_update`, `chunk_state_output`); `output_t` plus `output_chaining_value`/`output_root_bytes`; parallel subtree helpers `compress_chunks_parallel`, `compress_parents_parallel`, `blake3_compress_subtree_wide`, `compress_subtree_to_parent_node`; hasher lifecycle `llvm_blake3_hasher_init*`, `llvm_blake3_hasher_update`, `llvm_blake3_hasher_finalize`, `llvm_blake3_hasher_finalize_seek`, `llvm_blake3_hasher_reset`; lazy-merging helpers `hasher_merge_cv_stack` and `hasher_push_cv`.
- Dependencies/configuration: depends on `blake3_impl.h` for compression backends, SIMD-degree detection, constants, and optional TBB hooks; `LLVM_MEMORY_SANITIZER_BUILD` triggers `__msan_unpoison`; `BLAKE3_USE_TBB` enables threaded subtree joining.
- Integration role: authoritative algorithm implementation used by LLVM’s Support library, with portable correctness logic and hooks for SIMD/back-end dispatch.
- Risks: tree-merging/finalization logic is subtle, especially root handling, “lazy merging,” partial chunks, and the special SIMD-degree-1 cases. There are many zero-length and boundary-case guards to avoid UB. Correctness depends on keeping this portable logic consistent with SIMD/assembly backends.
- Study notes: the large comments are unusually valuable here. Read `blake3_hasher_update_base` and `llvm_blake3_hasher_finalize_seek` after understanding `chunk_state_*`; that reveals the tree structure and why the CV stack behaves differently from the reference implementation.
