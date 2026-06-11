# Research: sources/libabigail/src/abg-dwarf-reader.cc

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/libabigail/src/abg-dwarf-reader.cc`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/libabigail/src/abg-dwarf-reader.cc/chunk-73297243cdcd-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/libabigail/src/abg-dwarf-reader.cc/chunk-73297243cdcd-00002-of-00003_research.md` |
| 3 | 524288-552735 | `Docs/researches/chunks/sources/libabigail/src/abg-dwarf-reader.cc/chunk-73297243cdcd-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-73297243cdcd-00001-of-00003`

## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is the front half of libabigail’s DWARF-to-IR reader. It defines machinery for reading ELF/DWARF data, resolving symbols, building `abigail::corpus` / translation-unit IR, tracking DIE origins, canonicalizing equivalent DIEs, and handling delayed type/declaration fixups.

Important visible symbols include `abigail::dwarf::reader`, `die_source`, `offset_type`, `imported_unit_point`, `expr_result`, `dwarf_expr_eval_context`, and `offset_pairs_stack_type`. The `reader` derives from `elf_based_reader` and owns most corpus-building state: DIE-to-artifact maps, pretty-name caches, canonical DIE maps, WIP class/function-type maps, declaration-only class/enum queues, DIE parent maps, imported-unit maps, late-canonicalization queues, and debug/stat counters.

The main integration path is `reader::read_corpus()`, which first loads generic ELF corpus data through `elf::reader::read_corpus(status)`, validates debug info / alternate debug info presence, then delegates to `read_debug_info_into_corpus()`. That routine marks corpus origin as `DWARF_ORIGIN`, sets soname/needed/architecture/symtab, optionally restricts Linux kernel analysis to exported interfaces, builds DIE parent maps, walks compile units with `dwarf_next_unit`, builds translation units via `build_translation_unit_and_add_to_ir`, resolves declaration-only classes/enums, fixes virtual functions missing symbols, merges members across same-name classes, performs late type canonicalization, and sorts corpus functions/variables.

The file depends heavily on elfutils/libdw/libelf APIs: `Dwarf`, `Dwarf_Die`, `Dwarf_Attribute`, `Dwarf_Op`, `dwarf_next_unit`, `dwarf_offdie`, `dwarf_offdie_types`, `dwarf_attr_integrate`, `dwarf_form*`, `dwarf_getlocation`, `Elf`, `Elf_Scn`, `Elf_Data`, `GElf_*`, and ELF hash helpers. Libabigail dependencies include internal IR/corpus/suppression headers, symtab reader, ELF helpers, tools timers, interned strings, smart-pointer utilities, and canonicalization/hash APIs.

Symbol lookup is implemented through GNU hash, SysV hash, and full symtab scan paths. `lookup_symbol_from_elf()` prefers hash-table lookup only when demangling is not requested; otherwise it falls back to scanning the symbol table. GNU hash support is built around `gnu_ht`, `setup_gnu_ht`, `bloom_word_at`, and `lookup_symbol_from_gnu_hash_tab`. Public function lookup filters symbols to function/IFUNC/common types with global or weak binding.

Canonicalization is a major concern. The reader computes pretty or qualified DIE representations, groups potentially equivalent DIEs by interned representation, compares DIEs structurally with `compare_dies` / `compare_dies_during_canonicalization`, and caches canonical offsets separately for type and declaration DIEs per DIE source. `offset_pairs_stack_type` tracks recursive aggregate comparisons, redundant type pairs, dependency relationships, and cancellation of propagated canonical types when later comparison proves inequality.

The chunk also includes many DIE classifier/accessor helpers: language checks, anonymous DIE/data-member detection, string/constant/flag/reference attributes, origin DIE traversal, declaration locations, size/access/publicness tests, type/decl tag classification, pointer/reference/typedef peeling, method/`this` pointer detection, virtuality, inline status, and fast string-attribute comparison. These helpers form the low-level ABI interpretation layer for later IR builders.

Risks and study notes:
- The SysV hash lookup is explicitly documented as untested and “not known to work”; treat it as risky ABI tooling code.
- Many paths use `ABG_ASSERT` on external DWARF/ELF structure assumptions, so malformed or unusual binaries may abort rather than fail softly.
- State is dense and source-partitioned; mistakes in `die_source` handling can mix primary, alternate, and type-unit DIE offsets.
- Canonicalization depends on pretty representations plus structural comparison; changes to naming/printing helpers can affect type identity.
- `offset_pairs_stack_type::get_dependant_types` appears to recurse with the original pair `p` rather than each dependent pair when computing transitive closure, which is worth reviewing in the full file.
- The chunk ends mid-way through DWARF location-expression evaluation, so later operation handling and IR builder implementations are not visible here.

### Chunk 2: `chunk-73297243cdcd-00002-of-00003`

## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is DWARF-to-libabigail IR plumbing. It covers DWARF expression evaluation, DIE naming/pretty-printing, structural DIE comparison/canonicalization support, scope/import resolution, language mapping, and builders for translation units, namespaces, types, classes/unions/enums, functions, variables, arrays, references, pointers, and member pointers.

Important symbols and behavior:
- DWARF expression helpers: `op_is_arith_logic`, `op_is_control_flow`, `eval_quickly`, `eval_last_constant_dwarf_sub_expr`, `die_member_offset`, `die_location_address`, `die_virtual_function_index`.
- Bitfield layout handling: `read_and_convert_DW_at_bit_offset` converts obsolete `DW_AT_bit_offset` into `DW_AT_data_bit_offset`-style offsets, with endian-sensitive behavior.
- DIE name rendering: `die_qualified_type_name`, `die_type_name`, `die_qualified_decl_name`, `die_function_signature`, `die_class_or_enum_flat_representation`, `die_pretty_print_type`, `die_pretty_print_decl`.
- DIE comparison and canonicalization: `compare_dies`, `compare_as_type_dies`, `compare_as_decl_dies`, `try_canonical_die_comparison`, `return_comparison_result`, `propagate_canonical_type`, plus macros such as `ABG_RETURN`, `SET_RESULT_TO_FALSE`, and `RETURN_IF_COMPARISON_CYCLE_DETECTED`.
- Scope/import resolution: `get_parent_die`, `get_scope_die`, `get_scope_for_die`, `find_import_unit_point_before_die`, `find_import_unit_point_between_dies`.
- IR builders: `build_translation_unit_and_add_to_ir`, `build_namespace_decl_and_add_to_ir`, `build_type_decl`, `build_enum_type`, `add_or_update_class_type`, `add_or_update_union_type`, `build_qualified_type`, `build_pointer_type_def`, `build_reference_type`, `build_ptr_to_mbr_type`, `build_function_type`, `build_subrange_type`, `build_array_type`, `build_typedef_type`, `build_var_decl`, `build_function_decl`.
- Suppression gates: `function_is_suppressed`, `variable_is_suppressed`, `type_is_suppressed`, `get_opaque_version_of_type`.

Dependencies are heavy on elfutils/libdw (`Dwarf_Die`, `Dwarf_Op`, `dwarf_attr`, `dwarf_child`, `dwarf_siblingof`, `dwarf_dieoffset`, `dwarf_offdie`, `dwarf_getlocation`), DWARF constants (`DW_TAG_*`, `DW_AT_*`, `DW_OP_*`, `DW_LANG_*`), and libabigail IR types (`translation_unit`, `class_decl`, `union_decl`, `enum_type_decl`, `function_type`, `method_type`, `var_decl`, `array_type_def`, `qualified_type_def`, `elf_symbol`). The code also relies on reader-owned caches/maps for DIE-to-IR association, canonical DIE offsets, parent maps, import points, symbol lookup, suppression specs, and delayed canonicalization.

Integration role:
- This is a central conversion layer from raw DWARF DIEs into stable ABI IR.
- It decides which DIEs are ABI-relevant, resolves scopes and imported partial units, maps language and bounds semantics, builds type graphs, attaches ELF symbols, suppresses private/non-exported artifacts, and canonicalizes repeated or structurally equal types.
- The comparison engine supports canonicalization by structurally comparing DIEs while avoiding recursive cycles in aggregate/function/array types.

Visible risks and study notes:
- DWARF expression evaluation is intentionally partial. Unknown or unsupported ops are skipped by the evaluator, so offsets may be best-effort rather than complete.
- `op_is_arith_logic` handles `DW_OP_and` but does not set `result = true`, unlike other arithmetic/logical ops; that could prevent accumulator/`next_index` handling from matching the operation.
- `op_is_control_flow` appears to use the popped condition value as the `DW_OP_bra` jump offset rather than `op.number`; worth checking against DWARF semantics.
- `die_return_and_parm_names_from_fn_type_die` declares `first_parm` inside the child loop, so method parameter skipping may reset for each child.
- `build_or_get_var_decl_if_not_suppressed` increments `number_of_suppressed_variables` even on the “not suppressed” path; likely a statistics bug.
- Several paths use `ABG_ASSERT` for malformed DWARF assumptions, so debug builds may abort on unexpected producer output.
- Canonicalization depends on careful cache invalidation around recursive comparison cycles; `return_comparison_result` is the key function to study before changing comparison behavior.

### Chunk 3: `chunk-73297243cdcd-00003-of-00003`

## `sources/libabigail/src/abg-dwarf-reader.cc`

This chunk is the tail of DWARF DIE-to-IR construction plus public reader and ELF-symbol lookup entry points for libabigail’s DWARF frontend.

Purpose: it maps supported DWARF tags into libabigail IR declarations/types, attaches them to scopes, canonicalizes types, records DIE associations, and exposes helpers to create/reset readers and inspect ELF symbol tables.

Important symbols and behavior:
- `build_ir_node_from_die(...)` dispatches on `DW_TAG_*` and builds IR for base types, typedefs, pointer/reference/member-pointer types, qualified types, enums, classes/structs, unions, function types, arrays, subranges, namespaces/modules, variables, members, subprograms, and inlined subroutines.
- Type builders include `build_type_decl`, `build_typedef_type`, `build_pointer_type_def`, `build_reference_type`, `build_ptr_to_mbr_type`, `build_qualified_type`, `build_enum_type`, `add_or_update_class_type`, `add_or_update_union_type`, `build_function_type`, `build_array_type`, and `build_subrange_type`.
- Scope and integration helpers include `add_decl_to_scope`, `get_scope_for_die`, `rdr.cur_transl_unit()->get_global_scope()`, `rdr.global_scope()`, `rdr.scope_stack()`, and `rdr.associate_die_to_decl/type`.
- Canonicalization is triggered through `maybe_canonicalize_type` or `rdr.schedule_type_for_late_canonicalization`.
- Suppression/opacity is handled for enum/class/struct/union types via `type_is_suppressed`, `get_opaque_version_of_type`, and declaration-only scheduling through `rdr.maybe_schedule_decl_only_type_for_resolution`.
- Public-interface reachability is recorded when `rdr.load_all_types()` and `called_from_public_decl` are true, via `abi_corpus->record_type_as_reachable_from_public_interfaces`.

Special type helpers:
- `build_ir_node_for_void_type(reader&)`
- `build_ir_node_for_void_pointer_type(reader&)`
- `build_ir_node_for_variadic_parameter_type(reader&)`

These reuse canonical environment-owned builtin types, add their declarations to the current translation unit global scope if needed, and schedule late canonicalization.

Function and variable handling:
- Variables/members use `build_or_get_var_decl_if_not_suppressed`; static data members and exported/undefined globals are added to scope, associated with DIEs, and tracked through exported/undefined declaration lists.
- Subprograms skip artificial DIEs, handle `DW_AT_abstract_origin`, member-function linkage-name lookup, clone handling, suppression/drop checks, scope insertion, member-function finalization, exported/undefined tracking, and function-type canonicalization.
- Virtual member functions are deliberately not added to exported declarations here; comments say this happens after canonicalizing the parent type.

Reader/ELF API entry points:
- `create_reader(...)` wraps `reader::create(...)` and returns an `elf_based_reader_sptr`.
- `reset_reader(...)` dynamic-casts to concrete `reader&` and reinitializes it.
- `read_corpus_from_elf(...)` creates a DWARF reader and calls `read_corpus(status)`.
- `lookup_symbol_from_elf(...)` and `lookup_public_function_symbol_from_elf(...)` open an ELF file with libelf, delegate to overloads taking `Elf*`, then close resources.

Dependencies visible here:
- DWARF tags and attributes: `DW_TAG_*`, `DW_AT_specification`, `DW_AT_abstract_origin`.
- libelf/POSIX APIs: `elf_version`, `open`, `fstat`, `elf_begin`, `elf_end`, `close`, `Elf`.
- libabigail IR types: `decl_base_sptr`, `type_base_sptr`, `class_decl_sptr`, `union_decl_sptr`, `function_decl_sptr`, `var_decl_sptr`, `corpus_sptr`, `environment`, `corpus`.
- Reader state caches and work queues: DIE associations, scope stack, exported/undefined declaration tracking, late canonicalization, declaration-only type resolution.

Risks and study notes:
- Several early returns on file/ELF errors leak `fd` in the lookup helpers after successful `open` if `fstat` or `elf_begin` fails.
- The main dispatcher relies heavily on side effects: adding to scopes, associating DIEs, scheduling canonicalization, and updating exported/undefined lists.
- `ABG_ASSERT_NOT_REACHED` marks tags expected to be handled elsewhere, notably compile units, formal parameters, partial/imported units.
- Suppressed private opaque types are substituted with visible opaque declarations when available; this is important for ABI surface stability.
- The overload taking only `die` recomputes effective publicness before resolving scope, but passes the original `called_from_public_decl` into the deeper builder. This distinction matters for avoiding unnecessary type emission while still finding correct scopes.
