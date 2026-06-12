# Research: sources/linux/scripts/dtc/treesource.c

## Purpose
`treesource.c` is the DTS text front end/back end for dtc. It parses a source tree into `struct dt_info` through the lexer/parser globals, and it writes an in-memory device tree back to DTS syntax while preserving labels, reserve entries, phandle references, source annotations, and typed value markers where possible.

## Important APIs/data structures
- `dt_from_source(const char *fname)` drives parser setup and returns `parser_output`.
- `dt_to_source(FILE *f, struct dt_info *dti)` emits `/dts-v1/`, optional `/plugin/`, `/memreserve/`, and the root node.
- `property_add_marker()` and `add_phandle_marker()` maintain `struct marker` lists attached to `struct property::val`.
- `struct node`, `struct property`, `struct reserve_info`, `struct marker`, and `enum markertype` are the central data structures.

## Control flow
Parsing resets globals, pushes the source file, points `yyin` and `yylloc` at it, runs `yyparse()`, then fails hard on parser or syntax errors. Emission recursively visits nodes: write labels and node header, write each property through `write_propval()`, recurse into children, then close the node. Property emission first guesses missing type markers, then emits chunks according to marker type and delimiter tables.

## Dependencies
The file depends on `dtc.h` tree/value types and traversal macros, `srcpos.h` annotation helpers, parser globals (`yyin`, `yyparse`, `yylloc`), C library formatting/printing, and dtb endian helpers such as `dtb_ld32()`.

## Integration points
This module is used by dtc when source input or DTS output is selected. It integrates with the parser by consuming its global result and with later output paths by using the same `struct dt_info` tree shared by flattened and YAML emitters.

## Risks
Marker ordering is critical: duplicate or out-of-order markers can produce invalid syntax or dropped labels. Type guessing is heuristic, so binary data that looks like strings or cells can be emitted in a surprising representation. Phandle recovery depends on `get_node_by_phandle()` and can only warn when references are missing or truncated.

## Test/build signals
Useful signals are dtc parser tests, round-trip DTS-to-DTS comparisons, phandle/reference preservation tests, and builds that exercise `annotate` output. Warnings from short phandle properties or missing referenced nodes indicate malformed input rather than compile failures.
