# Research: sources/linux/tools/lib/python/kdoc/kdoc_parser.py

## Purpose
Implements the kernel-doc parser that reads C source/header files, extracts `/** ... */` documentation comments, matches them with following prototypes or declarations, and returns `KdocItem` objects plus exported-symbol data.

## Important APIs/Data Structures
`KernelDoc.parse_kdoc()` is the main entry point; `parse_export()` scans only `EXPORT_SYMBOL*` lines. `KernelEntry` stores one pending documentation block, including sections, parameter descriptions, warnings, prototype text, line numbers, and brace state. The `state` class enumerates parser states, while module-level `KernRe` patterns define kernel-doc syntax.

## Control Flow
`parse_kdoc()` streams the file line by line, dispatching to `state_actions`. Comment parsing moves from `NORMAL` to `NAME`, then body/section states, then `PROTO`. Prototype handling branches into function, enum, typedef, struct/union, variable, syscall, and tracepoint-specific parsing before `output_declaration()` stores a `KdocItem`.

## Dependencies
Uses `kdoc.c_lex.CTokenizer`, `tokenizer_set_log`, `kdoc.kdoc_re.KernRe`, `kdoc.kdoc_item.KdocItem`, Python `re`, `sys`, and caller-provided `config`/`xforms`.

## Integration Points
Output consumers filter and render the `KdocItem` list. `xforms` is expected to provide `apply("func"|"struct"|"var", text)`. Export detection supports filtering public API docs.

## Risks
Parsing is regex/state-machine based and sensitive to unusual C syntax, macro formatting, nested declarations, and line continuations. Several paths emit warnings rather than hard failures, so bad docs can degrade silently unless warnings are enforced. Python before 3.7 can produce unstable parameter ordering.

## Test/Build Signals
Exercise with kernel-doc unit fixtures covering functions, typedefs, anonymous structs/unions, enums, macros, syscalls, tracepoints, inline doc sections, bad identifiers, and `EXPORT_SYMBOL_NS`. Build signal is successful import plus downstream kdoc output generation without warnings for known-good C inputs.
