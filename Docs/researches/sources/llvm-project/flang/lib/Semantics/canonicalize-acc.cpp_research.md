# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-acc.cpp

## Purpose
`canonicalize-acc.cpp` rewrites OpenACC parse-tree constructs after DO canonicalization so loop-associated OpenACC constructs own their corresponding `DoConstruct`. This gives later structural checking and semantic analysis explicit scopes.

## Important APIs/data structures
The public API is `bool CanonicalizeAcc(parser::Messages &, parser::Program &)`. The internal `CanonicalizationOfAcc` visitor operates on `parser::Block` lists and rewrites `parser::OpenACCLoopConstruct` and `parser::OpenACCCombinedConstruct`.

Important helpers include `CheckTileClauseRestriction`, `CheckDoConcurrentClauseRestriction`, `moveCompilerDirectivesBefore`, `RewriteOpenACCLoopConstruct`, and `RewriteOpenACCCombinedConstruct`.

## Control flow
The visitor walks the program and post-visits each `parser::Block`. For each OpenACC loop or combined construct, it moves immediately following compiler directives before the OpenACC construct, then looks at the next block element. If that element is a `DoConstruct`, it moves the DO into the OpenACC construct's optional nested DO slot and erases the original block element.

After nesting the DO, it checks that the loop has loop control, rejects TILE on DO CONCURRENT, and validates that TILE sizes are matched by enough tightly nested loops. Stray `AccEndCombinedDirective` nodes produce errors.

## Dependencies
The file depends on `canonicalize-acc.h`, parser tree walking, and semantic tools for diagnostics and source spelling. It uses `parser::Unwrap`, `parser::Block`, OpenACC clause/directive parse nodes, and `parser::Messages`.

## Integration points
This pass is expected to run after DO loop canonicalization, as stated by the file comments. `check-acc-structure.cpp` assumes structured OpenACC constructs when checking associated loops and blocks. `unparse.cpp` prints the structured OpenACC constructs created here.

## Risks
The pass mutates block lists in place with move semantics; iterator handling must stay correct when nodes are erased or inserted. It only associates immediately following DO constructs after skipping compiler directives moved ahead of the ACC node. TILE tight-nesting validation intentionally skips compiler directives but not arbitrary executable constructs.

## Test/build signals
Tests should cover ACC LOOP and combined constructs followed by DO, missing DO diagnostics, compiler directives between ACC and DO, DO CONCURRENT with TILE, TILE requiring multiple nested loops, and unmatched end combined directives. Build signal is inclusion in `FortranSemantics`.
