# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UseAfterMoveCheck.cpp

## Purpose
Implements path-sensitive-ish detection of local variables used after `std::move`, `std::forward`, or configured invalidation functions without reinitialization.

## Important APIs/data structures
Defines `UseAfterMove`, internal `UseAfterMoveFinder`, reinitialization matchers, invalidation name matching, smart-pointer moved-from handling, annotation support, and diagnostic emission with unsequenced/later-loop notes.

## Control flow
The top-level matcher binds move/invalidation calls, the moved variable, containing function/lambda/constructor context, and optional derived-to-base casts. `check()` gathers code blocks after the move, then `UseAfterMoveFinder` builds CFGs, maps statements to blocks, finds decl refs and reinitializations, walks successors until a use without saving reinit is found, and emits the primary diagnostic plus notes.

## Dependencies
Uses CFG, CFG reachability, `ExprSequence`, `StmtToBlockMap`, AST matchers, annotations, lexer/source APIs, tidy matcher utilities, and option parsing.

## Integration points
Implements `UseAfterMoveCheck.h`; module registration is outside this listed source set.

## Risks
The analysis is intra-procedural and local-variable focused; it has heuristic handling for smart pointers, annotations, sequencing, loops, constructor initializers, and configured functions, so both false positives and false negatives are possible around aliases or complex control flow.

## Test/build signals
Tests should cover sequencing, loops, reinitialization patterns, standard containers/resettable owners, custom invalidation/reinit functions, lambdas, constructor initializers, base casts, annotations, templates, try_emplace suppression, and smart pointer dereferences.
