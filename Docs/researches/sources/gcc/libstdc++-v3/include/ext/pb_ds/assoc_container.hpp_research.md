# Research: sources/gcc/libstdc++-v3/include/ext/pb_ds/assoc_container.hpp

## Purpose
This header is the public template front door for libstdc++ PBDS associative containers. It defines the user-visible wrapper classes for hash tables, trees, tries, and list-update containers, while delegating real implementations to base classes chosen by compile-time dispatch.

## Important APIs/Data Structures
- `basic_hash_table`: common base wrapper for hash-based containers.
- `cc_hash_table`: collision-chaining hash table.
- `gp_hash_table`: general-probing hash table.
- `basic_branch`: common base wrapper for tree/trie containers.
- `tree`: tree-based associative container wrapper.
- `trie`: trie-based associative container wrapper.
- `list_update`: list-update associative container wrapper.
- Dispatch macros:
  - `PB_DS_HASH_BASE`
  - `PB_DS_CC_HASH_BASE`
  - `PB_DS_GP_HASH_BASE`
  - `PB_DS_BRANCH_BASE`
  - `PB_DS_TREE_BASE`
  - `PB_DS_TRIE_BASE`
  - `PB_DS_LU_BASE`

## Control Flow
- Each wrapper class inherits from a dispatched base produced by `detail::container_base_dispatch` and policy typelists.
- Constructors simply forward policy objects such as hash functions, equality predicates, comparison functions, probe functions, resize policies, or access traits into the chosen base implementation.
- Range constructors populate the structure through `copy_from_range`.
- Assignment operators use copy-and-swap rather than direct mutation, giving strong exception-safety behavior if the base `swap` is correct.
- The header itself does not implement insert/erase/find algorithms; it defines the composition layer that binds template parameters and policies into concrete containers.

## Dependencies
- `<ext/typelist.h>`.
- PBDS dispatch and policy headers such as `tag_and_trait.hpp`, `standard_policies.hpp`, `container_base_dispatch.hpp`, and branch-policy traits.
- Standard allocator and functional types through transitive dependencies.

## Integration Points
- This is the public PBDS include that higher-level code uses to instantiate associative containers.
- It feeds PBDS implementation classes in `ext/pb_ds/detail/...` by packaging policy types and tags into the exact base-class form those implementations expect.
- `tree` integrates with node-update policies and eventually reaches headers like `detail/bin_search_tree_/bin_search_tree_.hpp`.

## Risks
- Heavy use of macros and policy typelists makes the inheritance graph difficult to read and debug.
- Most correctness is delegated to dispatched bases, so wrapper changes can have wide but non-obvious effects.
- Copy-and-swap assignment assumes `swap` is cheap and correct for each underlying implementation.
- Template error messages from this layer can be difficult because failures often originate deep inside dispatched bases.

## Test/Build Signals
- Build coverage should instantiate each major wrapper family with representative policies.
- Range-constructor, copy-constructor, assignment, and `swap` behavior are the main direct behaviors defined here.
- A strong build signal is whether dispatch selects valid bases for combinations of tags and policy typelists.
