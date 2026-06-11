# Research: sources/libabigail/include/abg-ini.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-ini.h`
- Purpose: declares an in-memory model and parser/writer API for INI-style config files plus a small function-call-expression parser.
- Important symbols:
  - Property hierarchy: `property`, `simple_property`, `list_property`, `tuple_property`.
  - Value hierarchy: `property_value`, `string_property_value`, `list_property_value`, `tuple_property_value`.
  - `config` and nested `config::section`.
  - Parsing/writing helpers: `read_sections`, `read_config`, `write_sections`, `write_config`.
  - `function_call_expr` and `read_function_call_expr`.
- Dependencies: STL streams/strings/vectors, smart pointers.
- Integration role: configuration substrate for libabigail tooling and suppression/config parsing.
- Risks:
  - Polymorphic tree model relies on runtime type tests like `is_string_property_value`; callers must downcast carefully.
  - `as_string()` exists on composite values too, so stringification semantics matter.
- Study notes: tuple/list support means this is richer than flat INI parsing; the `function_call_expr` parser likely supports embedded DSL-like config values.
