# Research: sources/llvm-project/flang/lib/Semantics/canonicalize-directives.cpp

## Purpose
`canonicalize-directives.cpp` moves compiler directives that semantically belong to executable code out of specification parts and checks that loop directives are followed by an appropriate loop construct.

## Important APIs/data structures
The public API is `bool CanonicalizeDirectives(parser::Messages &, parser::Program &)`. The internal `CanonicalizationOfDirectives` visitor stores a `parser::Messages &` and a list of `common::Indirection<parser::CompilerDirective>` called `directivesToConvert_`.

Key helpers are `IsExecutionDirective`, `Post(parser::SpecificationPart &)`, `Pre(parser::ExecutionPart &)`, `Post(parser::Block &)`, and `CheckLoopDirective`.

## Control flow
When leaving a specification part, the pass scans its compiler directive list and moves execution-only directives into `directivesToConvert_`. When entering the following execution part, it inserts those directives at the start of the execution block as executable constructs and clears the pending list.

When leaving a block, the pass scans for compiler directives that require a following loop. `CheckLoopDirective` skips adjacent compiler directives and warns if the next relevant construct is not a `DoConstruct`, `OpenACCLoopConstruct`, or `OpenACCCombinedConstruct`.

## Dependencies
The file depends on parser tree walking, semantic tools, parser message literals, `parser::CompilerDirective`, `parser::SpecificationPart`, `parser::ExecutionPart`, and `parser::Block` shapes.

## Integration points
This canonicalization normalizes compiler directives before later semantic checks and code generation. It cooperates with ACC canonicalization by accepting OpenACC loop and combined constructs as valid loop followers.

## Risks
`directivesToConvert_` is global visitor state and assumes traversal order pairs a specification part with its execution part. Loop validation is warning-based and only checks immediate post-directive structure after skipping compiler directives. The directive classification in `IsExecutionDirective` must be updated when new execution-only compiler directives are added.

## Test/build signals
Tests should cover execution directives at specification/execution boundaries, multiple adjacent directives, loop directives before normal DO and OpenACC loop constructs, and warnings when no loop follows. Build signal is compilation into `FortranSemantics`.
