# Research: sources/llvm-project/clang/include/clang/AST/MangleNumberingContext.h

Source group: `group-004771-6fc0e21979c9`
Grouped report: `Docs/researches/groups/group-004771-6fc0e21979c9_research.md`

## `sources/llvm-project/clang/include/clang/AST/MangleNumberingContext.h`
- Purpose: abstracts numbering of lambdas, blocks, and local statics for mangling.
- Important symbols: pure virtual `getManglingNumber` overloads for lambda call operators, blocks, vars, and tags; `getStaticLocalNumber`; optional `getDeviceManglingNumber`; built-in `LambdaIndex`/`getNextLambdaIndex()` sequence for module deduplication.
- Dependencies/configuration: minimal header, only forward declarations plus intrusive ref-count support elsewhere.
- Integration role: decouples numbering policy from mangler implementation, especially where ABI rules or device/host dual-numbering differ.
- Risks: numbering must be stable and source-order aware; the interface leaves policy entirely to implementations, so mismatched implementations can produce ABI differences. `getNextLambdaIndex()` is explicitly not ABI-dependent and serves a different purpose from mangling numbers.
- Study notes: keep “mangling number” and “lambda index” separate; the file calls that distinction out.
