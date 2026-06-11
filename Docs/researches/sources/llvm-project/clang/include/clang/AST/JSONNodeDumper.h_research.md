# Research: sources/llvm-project/clang/include/clang/AST/JSONNodeDumper.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/JSONNodeDumper.h`
- Purpose: implements JSON AST dumping for declarations, statements, types, comments, template arguments, attributes, clauses, and APValues.
- Important symbols: `NodeStreamer` manages deferred child emission into nested JSON arrays/objects; `JSONNodeDumper` combines many visitor bases to serialize node-local details; `JSONDumper` is the traversal adapter that handles higher-level template/redecl traversal patterns.
- Dependencies/configuration: depends on broad AST visitor infrastructure, comment visitors, `ASTNameGenerator`, `PrintingPolicy`, and `llvm::json::OStream`. Location emission is source-manager aware and tracks filename/line reuse state.
- Integration role: this is Clang’s structured AST inspection path, useful for tooling and diagnostics where plain text dumps are insufficient. It serializes semantic references (`createBareDeclRef`, `createQualType`, cast paths, access specifiers) rather than just syntax.
- Risks: output stability is explicitly not promised across major releases. `NodeStreamer` uses deferred lambdas and implicit `"inner"` arrays, so modifying traversal structure can easily change emitted JSON shape. Template specialization dumping contains explicit workarounds for redecl ranges yielding less-specific types.
- Study notes: distinguish `JSONNodeDumper` (node payload writer) from `JSONDumper` (AST traversal policy). The many `Visit*` declarations indicate this is effectively the JSON formatting backend for the AST visitor stack.
