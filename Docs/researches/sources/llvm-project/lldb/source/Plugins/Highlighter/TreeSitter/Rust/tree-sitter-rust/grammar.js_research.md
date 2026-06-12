# Research: sources/llvm-project/lldb/source/Plugins/Highlighter/TreeSitter/Rust/tree-sitter-rust/grammar.js

## Purpose
This file is the Tree-sitter grammar specification for Rust used by LLDB's Rust highlighter. It describes Rust lexical and syntactic structure so the Tree-sitter CLI can generate a C parser.

## Important APIs/data structures
The grammar exports `grammar({ name: 'rust', ... })`. Important constants include `PREC` for expression precedence, `numericTypes`, `primitiveTypes`, and `TOKEN_TREE_NON_SPECIAL_PUNCTUATION`. It declares extras for whitespace and comments, external tokens for string/raw-string/float/doc-comment handling, supertypes for expressions/types/literals/declarations/patterns, inline rules for common path/token forms, conflict sets for ambiguous Rust constructs, and `word: $.identifier`.

## Control flow
Tree-sitter consumes the declarative rule graph rather than executing application control flow. The top-level `source_file` optionally starts with a shebang and repeats statements. Statement rules branch into expression statements and declaration statements. Declarations cover macros, modules, structs, unions, enums, extern crates, const/static/type/function/impl/trait/use/let items. Types cover references, pointers, generics, arrays, tuples, functions, `impl`, `dyn`, never type, primitive aliases, and bounds. Expressions cover unary, reference, try, binary, assignment, casts, calls, literals, paths, arrays, tuples, macros, blocks, conditionals, matches, loops, closures, and field/index/await access. Pattern and literal sections define matchable syntax, doc comments, identifiers, and helper separators.

## Dependencies
The grammar depends on the Tree-sitter JavaScript DSL and an external scanner that provides tokens including string content, raw string boundaries/content, floats, doc-comment markers/content, and an error sentinel. Generated parser output also relies on highlight queries consumed by the LLDB CMake helper.

## Integration points
`add_tree_sitter_grammar` reads this file to generate `parser.c` for the `tree-sitter-rust` target. The generated parser exports `tree_sitter_rust()`, which `RustTreeSitterHighlighter` returns to the generic `TreeSitterHighlighter`.

## Risks
The grammar intentionally accepts some non-standard or compatibility forms, such as `static ref` for `lazy_static`, which is useful for highlighting but may differ from strict Rust parsing. Large conflict sets and macro token-tree handling can affect parser performance or ambiguity resolution. Keeping external token order synchronized with `scanner.c` is critical.

## Test/build signals
Build signals are successful Tree-sitter parser generation and C compilation. Parser tests should include macros, nested token trees, generics/turbofish, let-chains, closures, doc comments, raw strings, nested blocks, pattern variants, and ambiguous type-versus-pattern constructs.
