# Research: sources/llvm-project/flang/unittests/Semantics/OpenMPUtils.cpp

## Purpose
This unit test validates OpenMP loop affected-nest-depth calculation for simple `do`, `collapse`, and combined `collapse`/`ordered` clauses in parsed Fortran source.

## Important APIs/Data Structures
The `OpenMPUtilsTest` fixture owns a temporary input file, `CompilerInstance`, and `CompilerInvocation`. Tests call `executeCompilerInvocation()` and `semantics::omp::GetAffectedNestDepthWithReason()` on `parser::OpenMPLoopConstruct::BeginDir()`.

## Control Flow
Each test writes a small Fortran program with OpenMP directives, configures `ParseSyntaxOnly`, captures semantic diagnostics, invokes the compiler, unwraps the parse tree down to the first OpenMP loop construct, and checks the returned depth value.

## Dependencies
It depends on Flang frontend compiler instance/invocation/options, parser parse-tree and parsing state, semantics OpenMP utilities, LLVM filesystem/target/triple utilities, and gtest.

## Integration Points
The tests exercise the OpenMP utility through real parser/frontend setup rather than constructing directive nodes by hand, so they cover integration between parsing, frontend options, and semantic utility logic.

## Risks
The fixture creates files in the current working directory and assumes cleanup succeeds. AST unwrapping is tightly coupled to the exact source snippets, so parser tree shape changes can require updates.

## Test/Build Signals
Passing tests show parse success and expected affected nest depths of 1 for no clauses, 2 for `collapse(2)`, and 3 when `ordered(3)` dominates `collapse(2)`.
