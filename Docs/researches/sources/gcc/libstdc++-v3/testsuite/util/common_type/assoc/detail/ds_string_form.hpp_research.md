# Research: sources/gcc/libstdc++-v3/testsuite/util/common_type/assoc/detail/ds_string_form.hpp

## Purpose
This header converts PBDS associative container categories and policies into canonical textual and XML descriptions for test and benchmark reporting.

## Important APIs/Data Structures
- Primary template `ds_string_form<Cntnr, Tag>` is specialized by container category.
- Specializations exist for `cc_hash_tag`, `gp_hash_tag`, `rb_tree_tag`, `splay_tree_tag`, `ov_tree_tag`, `list_update_tag`, and `pat_trie_tag`.
- Tree and trie helpers consult `tree_supports_order_statistics`, `trie_supports_order_statistics`, `trie_supports_prefix_search`, `resize_policy_string_form`, `probe_fn_string_form`, and `store_hash_string_form`.

## Control Flow
- `name()` composes compact identifiers from container tag and policy-specific helper names.
- `desc()` builds nested XML fragments describing container type, policies, and optional node-update capabilities.
- For trees, a shared `tree_ds_string_form` helper centralizes order-statistics detection.

## Dependencies
- Includes PBDS tag traits plus multiple helper headers from the same directory and `<io/xml.hpp>`.

## Integration Points
- Consumed by `common_type/assoc/string_form.hpp`, which selects between PBDS and native container formatting.
- Output strings feed XML benchmark formatters and container naming in test reports.

## Risks
- It assumes each PBDS container exposes specific member typedefs like `comb_hash_fn`, `resize_policy`, `node_update`, and `access_traits`.
- Report identity can drift if any helper's naming convention changes.

## Test/Build Signals
- No direct runtime logic is present.
- Formatting regressions surface indirectly in benchmark XML or any code that instantiates `string_form<Cntnr>`.
