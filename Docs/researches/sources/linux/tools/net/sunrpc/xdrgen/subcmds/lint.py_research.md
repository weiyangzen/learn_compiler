# Research: sources/linux/tools/net/sunrpc/xdrgen/subcmds/lint.py

## Purpose
`lint.py` implements the `xdrgen lint` subcommand, performing lexical, syntax, and AST-transform validation without emitting generated code.

## Important APIs/Data Structures
The only public function is `subcmd(args)`. It constructs the shared parser and calls `transform_parse_tree()` to catch semantic errors such as undefined types.

## Control Flow
`subcmd()` reads the input file, parses it with the custom error handler, transforms the parse tree, and returns 0 on success. `XdrParseError` and Lark `VisitError` paths return 1 after diagnostics.

## Dependencies
It depends on `xdr_parse` for parser/error handling and `xdr_ast` for AST transformation. Logging is set to DEBUG for Lark.

## Integration Points
The top-level CLI routes `xdrgen lint` here. It is the safest preflight before invoking declaration, definition, or source generation.

## Risks
Lint validates parser and AST support but does not instantiate every code generator, so generator-specific `NotImplementedError` paths can still appear in other subcommands.

## Test/Build Signals
A valid specification exits zero and emits no generated code. Bad syntax or semantic errors should exit one with a caret diagnostic.
