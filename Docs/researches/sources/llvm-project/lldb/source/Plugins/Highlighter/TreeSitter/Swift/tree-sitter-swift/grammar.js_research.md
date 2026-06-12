# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Swift/tree-sitter-swift/grammar.js

## Purpose
This file is the Tree-sitter grammar specification for Swift used by LLDB's Swift highlighter. It defines Swift lexical structure, expression/declaration syntax, contextual keywords, semicolon inference, directives, and ambiguity handling for parser generation.

## Important APIs/data structures
The grammar exports `grammar({ name: "swift", ... })`. Important tables include `PRECS`, `DYNAMIC_PRECS`, digit token helpers, and `LEXICAL_IDENTIFIER`, which conditionally supports emoji identifiers depending on Tree-sitter CLI version variables. The grammar declares extensive `conflicts`, whitespace/comment extras, and many external tokens for multiline comments, raw strings, implicit/explicit semicolons, cross-line operators, contextual keywords, custom operators, hash/directive tokens, and `try!` suppression.

## Control flow
The top-level `source_file` parses an optional shebang and semicolon-separated top-level statements. Lexical rules define identifiers, numeric literals, strings, raw strings, interpolation, regex literals, and comments. Type rules cover user, tuple, function, array, dictionary, optional, metatype, opaque/existential, parameter-pack, protocol-composition, and suppressed-constraint forms. Expression rules cover unary, binary, ternary, calls, constructors, navigation, macros, literals, closures, if/switch/do/guard/loop statements, key paths, try/await, assignment, and directives. Declaration rules cover imports, properties, typealiases, functions, macros, classes/structs/actors/extensions/enums, protocols, initializers, deinitializers, subscripts, operators, precedence groups, associated types, attributes, patterns, and modifiers.

## Dependencies
The grammar depends on Tree-sitter's JavaScript DSL and its external scanner in `scanner.c`. Token order between `externals` and the scanner enum must remain synchronized. It also depends on highlight/local/injection query files for downstream tooling and LLDB highlight query generation.

## Integration points
`add_tree_sitter_grammar` runs the Tree-sitter CLI over this file to generate `parser.c` for the `tree-sitter-swift` target. The generated parser exports `tree_sitter_swift()`, consumed by `SwiftTreeSitterHighlighter`.

## Risks
Swift has many contextual keywords and newline-sensitive constructs, so grammar correctness depends heavily on scanner cooperation and declared conflicts. The emoji identifier branch relies on Tree-sitter CLI version globals and falls back when unavailable. Regex, operator, `try`/`await`, trailing closure, and pattern ambiguities are explicitly managed and can regress with language changes.

## Test/build signals
Build validation is successful parser generation and C compilation. Parser tests should include semicolon inference across newlines, comments, raw strings with interpolation, regex literals, contextual keywords, declarations, modifiers, trailing closures, `try`/`await`, directives, key paths, macros, and type parameter packs.
