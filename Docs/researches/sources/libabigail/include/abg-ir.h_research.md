# Research: sources/libabigail/include/abg-ir.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-ir.h`
- Purpose: main internal representation of libabigail ABI artifacts: environment, locations, scopes, types, declarations, functions, classes, symbols, templates, visitors, and comparison/change machinery.
- Important symbols:
  - Core infrastructure: `environment`, `location`, `location_manager`, `translation_unit`, `type_maps`.
  - Base hierarchy: `type_or_decl_base`, `decl_base`, `scope_decl`, `type_base`.
  - Type nodes: `type_decl`, `qualified_type_def`, `pointer_type_def`, `reference_type_def`, `ptr_to_mbr_type`, `array_type_def::subrange_type`, `enum_type_decl`, `typedef_decl`, `function_type`, `method_type`, `class_decl`, `union_decl`.
  - Declaration nodes: `var_decl`, `function_decl`, `function_decl::parameter`, `method_decl`, namespace/template declarations.
  - ELF-facing IR: `elf_symbol` and `elf_symbol::version`.
  - Traversal/comparison: `ir_node_visitor`, `change_kind`, many `equals(...)` overloads.
- Dependencies: `abg-cxx-compat.h`, `abg-fwd.h`, `abg-traverse.h`, `abg-config.h`, STL containers/algorithms.
- Integration role: central ABI model consumed by readers, hashers, diff engines, suppressions, and output backends.
- Risks:
  - Extremely large API surface with many ownership conventions (`shared_ptr` for owners, `weak_ptr` for type references, raw pointers in some pimpl/context spots).
  - Multiple inheritance is pervasive (`decl_base` + `type_base`, template/member wrappers), making construction/equality/canonicalization subtle.
  - Caching of names/hash values and manual friend-heavy mutation increases invalidation complexity.
  - Performance-sensitive raw `priv*`/manual pimpl choices mean lifetime bugs would be severe.
- Study notes: begin with the comments on memory management, then `environment`, `translation_unit`, `type_or_decl_base`, and only then the derived node classes. The file is the conceptual center of the repository subset.
