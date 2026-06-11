# Research: sources/libabigail/include/abg-libxml-utils.h

Source group: `group-004732-9d30ba02a72a`
Grouped report: `Docs/researches/groups/group-004732-9d30ba02a72a_research.md`

## `sources/libabigail/include/abg-libxml-utils.h`
- Purpose: thin libxml2 utility layer wrapping raw XML reader/string pointers in shared pointers and exposing escaping helpers.
- Important symbols:
  - `reader_sptr`, `xml_char_sptr`
  - deleters `textReaderDeleter`, `charDeleter`
  - reader constructors: `new_reader_from_file`, `new_reader_from_buffer`, `new_reader_from_istream`
  - string conversion: `xml_char_sptr_to_string`
  - macros for common libxml calls: `XML_READER_GET_NODE_NAME`, `XML_READER_GET_NODE_TYPE`, `XML_READER_GET_ATTRIBUTE`, `XML_NODE_GET_ATTRIBUTE`, `CHAR_STR`
  - XML escape/unescape helpers for strings/comments
  - `sptr_utils::build_sptr` specializations for `xmlTextReader` and `xmlChar`
- Dependencies: libxml2, streams/memory, `abg-sptr-utils.h`.
- Integration role: shared XML plumbing used by ABIXML reader/writer code to keep libxml resource management uniform.
- Risks:
  - Macro-based wrappers can obscure types and evaluation rules.
  - The API mixes RAII wrappers with raw libxml node pointers (`xmlNodePtr`), so ownership remains partially manual.
- Study notes: this is infrastructure, not parsing policy; pair it with `abg-reader.h` for actual ABIXML ingestion.
