# Research: sources/libabigail/include/abg-fwd.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-fwd.h`
- Purpose: massive forward-declaration and shared-type hub for libabigail, plus common typedefs and utility declarations.
- Important symbols:
  - Namespace-wide `using` imports (`shared_ptr`, `weak_ptr`, `vector`, `string`, etc.).
  - Forward declarations for comparison, regex, IR types, suppressions, symtab, plus many shared_ptr/weak_ptr typedefs.
  - A very large catalog of IR helper declarations: scope/type queries, lookup helpers, pretty printers, demangling, canonicalization helpers.
  - `ABG_ASSERT` macro wrapper preserving side effects even under `NDEBUG`.
- Dependencies: standard library, POSIX `regex_t`, `abg-interned-str.h`.
- Integration role: common include intended to reduce cyclic dependencies across the IR and frontend layers.
- Risks:
  - Very broad namespace pollution via `using namespace std::rel_ops;` and top-level `using` declarations.
  - Header size and declaration density increase compile-time and cognitive overhead.
  - Duplicated/overloaded declarations are easy to misread without implementation context.
- Study notes: use this as an index of the public IR helper surface; for ownership conventions, pair it with `abg-ir.h`.
