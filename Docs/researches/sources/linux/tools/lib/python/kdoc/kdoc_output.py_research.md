# Research: sources/linux/tools/lib/python/kdoc/kdoc_output.py

## Purpose

`kdoc_output.py` implements output filters and concrete renderers for parsed kernel-doc items. It supports a base no-op warning/filter layer plus ReST and man/troff formatting for functions, structs, unions, enums, typedefs, variables, and DOC sections.

## Important APIs and Data Structures

Key classes are `OutputFormat`, `RestFormat`, and `ManFormat`. `OutputFormat` defines output modes `OUTPUT_ALL`, `OUTPUT_INCLUDE`, `OUTPUT_EXPORTED`, and `OUTPUT_INTERNAL`, filter state, `set_config()`, `set_filter()`, `check_doc()`, `check_declaration()`, `msg()`, and `output_symbols()`. `RestFormat` adds highlighting, line-number markers, section output, and declaration renderers. `ManFormat` adds troff headers, date parsing, related-symbol tails, and table helpers. Module-level `KernRe` patterns recognize constants, functions, parameters, C types, members, function pointers, and tables.

## Control Flow

`output_symbols()` sets the symbol list and sends each `KdocItem` through `msg()`. Filtering decides whether a DOC block or declaration should be emitted based on mode, explicit symbols, exported tables, and nosymbol exclusions. ReST output builds directives and containers, highlights descriptive text except inside literal/code blocks, and emits parameter/member sections. Man output wraps base rendering with page headers/tails and converts selected tables.

## Dependencies

The module depends on `os`, `re`, `datetime`, `KernelDoc`, `type_param`, and `KernRe` from KDoc parser support modules.

## Integration Points

`kdoc_files.py` configures an `OutputFormat` subclass and calls `output_symbols()` through `KernelFiles.msg()`. Parsed item fields from `kdoc_item.py` are consumed throughout the renderers.

## Risks

Output correctness depends on parser-provided optional fields such as purpose, definition, full prototypes, default values, and parameter metadata. Highlight regexes must avoid corrupting literal blocks. Filtering exported/internal symbols depends on accurate function tables.

## Test and Build Signals

Signals include correct ReST directives for each declaration type, warning emission only for displayed symbols, line-number markers when enabled, man page headers honoring build timestamps, no highlighting inside literal blocks, and filters producing all/include/export/internal outputs as requested.
