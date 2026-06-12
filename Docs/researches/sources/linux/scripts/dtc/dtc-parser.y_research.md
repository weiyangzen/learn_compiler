# Research: sources/linux/scripts/dtc/dtc-parser.y

## Purpose
This Bison grammar parses DTS source into DTC's live tree model. It handles headers, memory reservations, node definitions, property values, labels, references, deletion directives, omit-if-unused directives, includes through lexer tokens, and integer expressions.

## Important APIs/Data Structures
The `%union` carries property names, label refs, bytes, `struct data`, array metadata, properties, nodes, reserve entries, integers, and flags. Grammar actions call tree/data builders such as `build_dt_info()`, `build_reserve_entry()`, `build_property()`, `build_node()`, `merge_nodes()`, `data_append_integer()`, and `data_add_marker()`.

## Control Flow
Parsing starts at `sourcefile`, combines headers and memreserve entries with a `devicetree`, and stores `parser_output`. Node rules merge root fragments and reference overlays. Property data rules merge strings, arrays, byte strings, references, and `/incbin/` data. Integer expression rules implement C-like precedence and report division by zero.

## Dependencies
It depends on Bison, the lexer tokens from `dtc-lexer.l`, `dtc.h`, `srcpos.h`, source-file relative opens, and global `treesource_error`.

## Integration Points
The generated parser is part of the `dtc` host tool's DTS frontend. Its markers drive later phandle/path fixups in `checks.c`, and its source positions feed diagnostics and annotation.

## Risks
Some grammar actions rely on relative parser stack positions for plugin flags, noted in comments. References are only allowed in 32-bit arrays. `/incbin/` data reads files during parsing and can fail due to path or seek errors. Error recovery is limited; many errors mark `treesource_error` and continue only where grammar permits.

## Test/Build Signals
Signals are successful parse into `parser_output`, precise syntax/source errors, correct merged overlays, and correct data markers for labels and references. Tests should include plugins, duplicate root fragments, delete directives, array widths, arithmetic expressions, `/incbin/`, and property-after-subnode errors.
