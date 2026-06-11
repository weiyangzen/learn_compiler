# Research: sources/libabigail/src/abg-ini.cc

Source group: `group-004736-c1ed4c7f6add`
Grouped report: `Docs/researches/groups/group-004736-c1ed4c7f6add_research.md`

## `sources/libabigail/src/abg-ini.cc`
- Purpose: implements a custom INI parser/writer plus a small parser for function-call expressions. It defines the config object model, property/value hierarchy, and stream-based parsing machinery.
- Important symbols/configuration:
  - Lexing helpers: `char_is_delimiter`, `char_is_property_value_char`, `char_is_section_name_char`, `char_is_property_name_char`, `char_is_function_name_char`, `char_is_function_argument_char`, `trim_white_space`.
  - Data model: `property`, `property_value`, `string_property_value`, `list_property_value`, `tuple_property_value`, `simple_property`, `list_property`, `tuple_property`, `config::section`, `config`.
  - Parser engine: `read_context` with buffered `peek/get/put_back`, escape handling, whitespace/comment skipping, and readers for names, values, properties, sections, and function calls.
  - Public APIs: `read_sections`, `read_config`, `write_sections`, `write_config`, `read_function_call_expr`.
- Dependencies: standard streams/strings plus `abg-fwd.h`, `abg-internal.h`, `abg-ini.h`.
- Integration role: configuration ingestion/serialization infrastructure for libabigail-style INI files; also reused for structured expression parsing.
- Risks:
  - Empty sections are dropped: `read_section()` returns nil unless at least one property is parsed.
  - `read_property()` treats missing `=` as a valid empty-valued `simple_property`, so syntax is permissive.
  - `read_function_call_expr()` returns `true` if argument parsing fails inside the loop, which can report success without a valid completed expression.
  - Escape handling is nonstandard: `\0`, `\a`, `\b`, `\r` become spaces, not literal control characters.
  - Cached string representations in `tuple_property_value` are not invalidated when callers mutate `get_value_items()` through the non-const accessor.
- Study notes: `read_context` is the key abstraction. The parser is hand-rolled and tolerant, so behavior is driven by these small character-class predicates more than by a formal grammar.
