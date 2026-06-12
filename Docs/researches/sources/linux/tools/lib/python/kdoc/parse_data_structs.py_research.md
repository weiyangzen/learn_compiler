# Research: sources/linux/tools/lib/python/kdoc/parse_data_structs.py

## Purpose
Converts C/uAPI source into ReStructuredText with cross-references for discovered defines, ioctls, enum values, typedefs, enums, and structs.

## Important APIs/Data Structures
`ParseDataStructs` owns `symbols` grouped by type, optional namespace, ignore/replace exception rules, and accumulated indented source text. `DEF_SYMBOL_TYPES` defines default Sphinx reference types and descriptions. `parse_file()`, `gen_output()`, `gen_toc()`, and `write_output()` are the main workflow methods.

## Control Flow
`parse_file()` reads an optional exceptions file, streams the source, stores each original line, folds continuation lines, strips comments, detects symbol definitions with regexes, and applies exception rules. `gen_output()` escapes ReST-sensitive characters, substitutes symbol references with delimiter-aware regexes, and cleans spacing. `gen_toc()` groups stored references by description and line number.

## Dependencies
Uses `os`, `re`, `sys`, and source/exception files. Output is plain ReST.

## Integration Points
Feeds documentation pages that want literal source with links into C-domain and `:ref:` targets. Exception files customize symbol suppression/replacement and C namespace.

## Risks
`apply_exceptions()` references `name` without defining it locally on error paths. Parsing is regex-based and can miss complex C declarations, macro-generated types, or unordered nested attributes. Replacement is global over escaped text and may affect unintended matching delimiters.

## Test/Build Signals
Test with headers containing ioctls, multiline comments, enum bodies, typedef aliases, namespace/replace/ignore rules, anonymous-looking declarations, and generated TOC output. Build signal is valid ReST with expected cross-reference roles.
