# Research: sources/libabigail/src/abg-ir.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/libabigail/src/abg-ir.cc`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/libabigail/src/abg-ir.cc/chunk-b6b0a06c3bab-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/libabigail/src/abg-ir.cc/chunk-b6b0a06c3bab-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/libabigail/src/abg-ir.cc/chunk-b6b0a06c3bab-00003-of-00004_research.md` |
| 4 | 786432-908791 | `Docs/researches/chunks/sources/libabigail/src/abg-ir.cc/chunk-b6b0a06c3bab-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b6b0a06c3bab-00001-of-00004`

## `sources/libabigail/src/abg-ir.cc` partial chunk

This chunk implements core libabigail IR infrastructure: interned strings, source locations, translation units, type maps, ELF symbols, environments, declaration/scope bases, type peeling/cloning helpers, member metadata, comparison support, and traversal hooks. It is foundational for ABI corpus construction, type canonicalization, ABI comparison, and binary symbol modeling.

Important visible symbols include `interned_string_pool`, `location_manager`, `type_maps`, `translation_unit`, `elf_symbol`, `elf_symbol::version`, `dm_context_rel`, `environment`, `type_or_decl_base`, `decl_base`, `scope_decl`, `global_scope`, and many helper functions such as `strip_typedef`, `peel_qualified_or_typedef_type`, `add_decl_to_scope`, `compute_aliases_for_elf_symbol`, and `compare_using_locations`.

Dependencies are mostly libabigail internal/public headers: `abg-interned-str.h`, `abg-ir.h`, `abg-corpus.h`, `abg-regex.h`, plus private headers `abg-corpus-priv.h`, `abg-comp-filter.h`, and `abg-ir-priv.h`. Standard dependencies include containers, smart pointers, streams, RTTI, hashing, and `<cxxabi.h>`. The file relies heavily on PIMPL structs, `shared_ptr`/`weak_ptr`, `dynamic_cast`, visitor traversal, interned names, and debug-only compile flags such as `WITH_DEBUG_SELF_COMPARISON` and `WITH_DEBUG_TYPE_CANONICALIZATION`.

Key implementation roles:
- `environment` owns shared canonicalization state, interned strings, config, canonical type maps, and singleton-like IR nodes for `void`, `void*`, and variadic parameter marker types.
- `translation_unit` ties a global scope, path metadata, language, address size, type maps, location manager, and corpus membership together.
- `scope_decl` owns member declarations/types/scopes, updates qualified names on insertion, sets translation units, tracks canonical types, and provides sorted caches.
- `decl_base` stores names, linkage names, locations, visibility, scope relationship, declaration/definition links, anonymous/naming typedef state, and cached pretty names.
- `elf_symbol` models ABI-relevant ELF symbol identity: name, type, binding, visibility, version, definition/common status, aliases, Linux kernel `ksymtab` metadata, CRC, namespace, and suppression state.
- Type comparison and canonicalization helpers use canonical pointers when available, hash prechecks, recursive comparison cycle detection, and environment-level comparison caches.
- Member helpers encode ABI layout facts: data-member offset, laid-out state, anonymous data-member nesting, member function const/ctor/dtor/virtual/vtable offset state.

Risks and notable visible issues:
- `expanded_location::operator==` compares columns with `column_ && l.column_` instead of equality; this treats any two nonzero columns as equal.
- `string_to_translation_unit_language("LANG_Fortran18")` returns `LANG_Fortran23`, likely a typo.
- `is_cplus_plus_language` includes C++03/11/14/20/23 and generic C++, but visibly omits `LANG_C_plus_plus_17`.
- `operator<<(std::ostream&, decl_base::visibility)` builds `r` but never writes it to `o`.
- Several helpers assume non-null/specific relationships and enforce with `ABG_ASSERT`; misuse can abort rather than fail gracefully.
- Many sorted caches are invalidated manually; mutations outside expected paths could leave stale ordering.
- Alias/common symbol chains are circular and require correct main-symbol invariants.

Study notes:
- Read this as the IR ownership and identity layer: scopes own declarations, translation units own scopes/types, and environments own cross-corpus canonicalization state.
- ABI comparison depends on both structural equality and canonical type identity; debug flags alter comparison diagnostics but not the public model.
- ELF symbol equality is intentionally ABI-aware: versions, publicness, definition/common state, CRC/namespace, and variable size matter; aliases can make differently named functions compare equal.
- Anonymous types and anonymous data members receive special handling because their ABI identity cannot rely only on source names.
- The chunk ends mid-helper near anonymous internal type naming, so name-building behavior is only partially visible here.

### Chunk 2: `chunk-b6b0a06c3bab-00002-of-00004`

## `sources/libabigail/src/abg-ir.cc`

This chunk implements core libabigail IR utilities for type naming, pretty/debug representations, type classification, lookup, synthesis, canonicalization, and base type behavior. It is central ABI infrastructure: most higher-level comparison, corpus lookup, DWARF/XML ingestion, and emission paths likely depend on these functions to identify and normalize IR nodes.

Important symbols include `get_type_name`, `get_function_type_name`, `get_method_type_name`, `get_pretty_representation`, `get_class_or_union_flat_representation`, `get_enum_flat_representation`, `get_debug_representation`, `types_are_compatible`, `classes_have_same_layout`, many `is_*` runtime type predicates, lookup helpers such as `lookup_type`, `lookup_class_type`, `lookup_function_type`, and mutation helpers `maybe_update_types_lookup_map`. Canonicalization is handled by `type_base::get_canonical_type_for`, `canonicalize`, `compare_canonical_type_against_candidate`, `candidate_matches_a_canonical_type_hash`, and `maybe_adjust_canonical_type`.

The naming logic distinguishes user-facing names from internal names. Internal names normalize anonymous types by kind and normalize “real” integral type spelling so ABI-equivalent forms such as `long int` and `long long int` can share canonicalization behavior when sizes match. Qualified, pointer, reference, function, and method names are constructed from underlying type names and interned through `environment`.

Dependencies are mostly internal IR services: `environment`, `corpus`, `translation_unit`, `type_maps`, `scope_decl`, `decl_base`, `type_base`, class/union/enum/function type nodes, `location`, `interned_string`, hash/canonical-type helpers, and traversal visitors. External ABI tooling relevance appears in `abi::__cxa_demangle`, ELF symbol handling in `maybe_adjust_canonical_type`, corpus origin checks such as `ELF_ORIGIN`, `NATIVE_XML_ORIGIN`, and `LINUX_KERNEL_BINARY_ORIGIN`, plus hash/index reuse for ABIXML canonicalization.

Lookup is map-first where possible. Translation units and corpora maintain per-kind maps keyed by interned qualified names, with slower scope walking fallback helpers. `lookup_type_in_map` prefers a non-declaration-only definition and otherwise returns the last registered type. There are also per-location maps for several type kinds. Synthesis routines rebuild qualified, pointer, reference, and function types in a target translation unit if constituent types can be found, then add them to global scope and canonicalize them.

Canonicalization groups types by internal pretty representation, then compares candidates against existing canonical types. It has special handling for declaration-only classes, ODR-relevant languages, ABIXML stored hashes, Linux kernel same-corpus/same-file optimization, debug self-comparison, and canonical type index assignment. After canonicalization, `maybe_adjust_canonical_type` backfills member function/static member symbols and exported function state on canonical classes, and reconciles artificial vs non-artificial function types.

Risks and sharp edges:
- `classes_have_same_layout` contains a suspicious base-specifier loop initialization: `s_bs_it = sc->get_base_specifiers().end()` means the loop body will not run, so base layout comparison may be skipped in this visible code.
- Several helpers assume non-null inputs after light checks, e.g. some `is_*` functions peel qualified types without verifying `is_type` returned non-null.
- `maybe_update_types_lookup_map` always pushes into vectors and does not deduplicate, so repeated registration can affect lookup ordering and memory.
- `get_cached_pretty_representation` warns that calling before full construction caches incomplete/wrong representations.
- Internal-name behavior must stay synchronized with external readers; comments specifically call out `die_qualified_name` in `abg-dwarf-reader.cc`.
- Location-based lookup is marked incomplete and currently returns only one type though comments say multiple types can share a location.
- Several debug paths use assertions or `abort`, which is acceptable for invariant violations but important when studying failure modes.

Study notes: this chunk is a good entry point for understanding libabigail’s type identity model. Read naming first, then lookup maps, then canonicalization. The key mental model is: textual/internal representation narrows candidates, structural equality confirms canonical identity, and canonical pointers become the fast equality path.

### Chunk 3: `chunk-b6b0a06c3bab-00003-of-00004`

## `sources/libabigail/src/abg-ir.cc`

This chunk implements a large central slice of libabigail’s in-memory ABI IR: namespace traversal, qualified/pointer/reference/member-pointer/array/enum/typedef/variable/function/class/method type and declaration behavior. The common pattern is private `priv` storage, lazy interned-name caches, `hash_value()` forwarding to cached hashing, `traverse(ir_node_visitor&)`, and equality helpers that classify ABI changes through `change_kind`.

Important symbols include `qualified_type_def`, `pointer_type_def`, `reference_type_def`, `ptr_to_mbr_type`, `array_type_def::subrange_type`, `array_type_def`, `enum_type_decl`, `typedef_decl`, `var_decl`, `function_type`, `method_type`, `function_decl`, `function_decl::parameter`, `class_or_union`, `class_decl`, `class_decl::base_spec`, and `method_decl`. Most equality operators delegate to `try_canonical_compare`, while free `equals(...)` functions do structural comparison and optionally set `LOCAL_TYPE_CHANGE_KIND`, `SUBTYPE_CHANGE_KIND`, or `LOCAL_NON_TYPE_CHANGE_KIND`.

Dependencies are mostly libabigail IR helpers and infrastructure: `environment` for string interning, canonical type comparison caches, void/variadic special types; `type_base`/`decl_base` and scope machinery; visitor state via `ir_node_visitor`; type predicates like `is_pointer_type`, `is_class_type`, `is_typedef`, `peel_qualified_type`; name builders like `array_declaration_name`, `pointer_declaration_name`, `get_name_of_reference_to_type`, `get_function_type_name`; ELF integration through `elf_symbol_sptr`, `elf_symbols_alias`, and `textually_equals`; and translation-unit language checks such as Ada-specific subrange rendering.

Integration role is core ABI modeling. Type nodes keep size/alignment synchronized with underlying/element types, build stable pretty/internal names for canonicalization, and expose traversal to walkers. Declarations for vars/functions/methods carry ELF symbols and linkage names so ABI comparison can prefer symbol identity over source spelling when appropriate. Class support tracks scoped members, anonymous data-member fixups, member-template lists, base specs, virtual member functions, vtable offsets, and maps used for lookup and comparison.

Notable risks and sharp edges:
- Several functions temporarily mutate objects during comparison, e.g. enum and function/variable comparisons clear names or linkage fields, then restore them. Exceptions or future early returns could corrupt cached state if not handled carefully.
- Some catch-all `catch (...) {}` blocks in pointer/reference constructors and setters suppress failures while leaving partial names/visibility.
- Lazy caches distinguish canonicalized and temporary states, but a few comments say cache invalidation happens “each invocation” while code only fills `temp_internal_qualified_name_` if empty.
- `array_type_def::update_size()` multiplies subrange lengths into `size_t`; large dimensions can overflow silently.
- `bound_value::operator==` compares the union through `unsigned_` even for signed values, relying on representation rather than signed accessor semantics.
- `function_type::append_parameter()` sets index to current vector size, unlike constructors/setters that use one-based parameter indexing except artificial `this`.
- `class_or_union::add_data_member()` asserts the member has no scope and then classifies default inserted `var_decl` as static in `insert_member_decl`, which is intentional API behavior but easy to misuse.
- Virtual method comparison intentionally ignores symbol/linkage differences in some paths, especially destructor clone handling, so ABI identity depends on vtable offset plus symbol-stripped method equivalence.

Study notes: focus on canonicalization and naming first, because most equality operators are thin wrappers around canonical comparison. Then study the free `equals` overloads for ABI-change classification. For C++ ABI behavior, pay special attention to `method_type::get_is_for_static_method`, `fixup_virtual_member_function`, `class_decl::get_virtual_mem_fns_map`, and `equals(const class_decl&, ...)`; those encode class layout, virtual table, and destructor-clone comparison policy.

### Chunk 4: `chunk-b6b0a06c3bab-00004-of-00004`

## `sources/libabigail/src/abg-ir.cc`

This chunk implements core libabigail IR behavior for class/union/template declarations, type comparison, hashing, traversal, pretty type-name construction, and some debug helpers.

Important symbols include deep `operator==/!=` overloads for `class_decl_sptr`, `class_or_union_sptr`, `union_decl_sptr`, member template pointers, and base spec pointers. These convert smart-pointer equality into pointed-object structural equality. `class_decl::traverse`, `union_decl::traverse`, `function_tdecl::traverse`, and `class_tdecl::traverse` implement visitor walking with cycle guards via `visiting()` and optional visited-type tracking in `ir_node_visitor`.

`union_decl` constructors initialize multiple IR base classes (`type_or_decl_base`, `decl_base`, `type_base`, `class_or_union`) and handle anonymous unions by suppressing linkage names. Equality delegates to canonical comparison through `try_canonical_compare`, while `equals(const union_decl&, ...)` uses comparison-cycle detection and environment-level comparison caching.

Template support is implemented through `template_decl`, `template_parameter`, `type_tparameter`, `non_type_tparameter`, `template_tparameter`, `type_composition`, `function_tdecl`, and `class_tdecl`. These store parameter lists, enclosing template weak pointers, template patterns, bindings, and composed/result types. Equality is mostly structural and defensive, using `dynamic_cast` plus recursion guards such as `comparison_started_`.

Hashing and canonicalization utilities are ABI-critical. `hash_type_or_decl`, `hash_type`, `hash_as_canonical_type_or_constant`, `peek_hash_value`, `get_exemplar_type`, `is_unique_type`, and `is_non_canonicalized_type` depend on canonical type pointers where possible. Non-canonicalized types are tightly constrained to unique types, void-pointer-equivalent types, declaration-only class/union cases, and typedef/pointer/reference cases to declaration-only class/union types.

The chunk also contains structural comparison helpers. `types_have_similar_structure` compares peeled typedef/CV-qualified types by kind, name, size, array dimensions, function signatures, pointer/reference targets, member pointer components, and non-static class data members. `type_has_sub_type_changes` compares pretty representations after typedef stripping. `integral_type_has_harmless_name_change` treats same-size/same-alignment integral renames as harmless.

Pretty-name construction for complex C/C++ declarators is handled by `stream_pretty_representation_of_fn_parms`, `pointer_declaration_name`, `array_declaration_name`, `ptr_to_mbr_declaration_name`, and helper routines for pointer-to-function, pointer-to-array, and pointer-to-member expressions. These functions integrate with environment string interning and canonicalization-sensitive naming via the `internal` flag.

Dependencies visible here include libabigail IR classes, environment interners/caches, regex helpers, hashing utilities, canonical comparison macros, smart pointers, RTTI, STL containers, streams, and type/query helpers such as `is_type`, `is_decl`, `is_class_or_union_type`, `strip_typedef`, `peel_qualified_or_typedef_type`, and `get_type_name`.

Integration role: this code is central to ABI IR identity, traversal, canonical hashing, template modeling, union/class member organization, and human/internal type representations. Downstream diffing, XML serialization consistency, canonical type comparison, and symbol/function ordering rely on these routines behaving deterministically.

Risks and study notes: `set_member_is_static` updates parallel static/non-static member lists by name, so duplicate names or stale list membership could produce subtle inconsistencies. Several equality paths catch all exceptions and return false, which avoids crashes but can hide programming errors. `hash_type_or_decl` aborts on unsupported decl kinds, making caller discipline important. Visitor visited-node tracking asserts canonicalization unless the type is explicitly allowed non-canonical. `function_tdecl::traverse` appears to traverse its pattern when `visit_begin(this)` returns false, unlike nearby traversal implementations; this is worth checking against the visitor contract in the full file. The pointer-to-member helper has a branch using `fn_type` where it is not set in that branch, which may indicate unreachable or erroneous code in the visible chunk.
