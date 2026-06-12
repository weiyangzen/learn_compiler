# Research: sources/llvm-project/lldb/tools/lldb-instr/Instrument.cpp

## Purpose
This Clang tooling program rewrites eligible LLDB SB API method bodies to include `LLDB_INSTRUMENT` or `LLDB_INSTRUMENT_VA` macros.

## Important APIs/Data Structures
Important classes are `SBVisitor`, `SBConsumer`, and `SBAction`. It uses `RecursiveASTVisitor`, `Rewriter`, `ASTFrontendAction`, `CommonOptionsParser`, `ClangTool`, and PCH container operations.

## Control Flow
`main` creates a ClangTool. `SBAction` sets a rewriter for each source file, `SBConsumer` traverses top-level declarations, and `SBVisitor::VisitCXXMethodDecl` filters methods, builds an instrumentation macro from `this` and parameter names, then inserts or replaces the first body child macro. `EndSourceFileAction` overwrites changed files.

## Dependencies
It depends on Clang AST, frontend, rewrite, serialization, and tooling APIs plus LLVM string/raw stream utilities.

## Integration Points
The utility targets public SB API method definitions whose canonical declaration is in a header, making it part of LLDB's instrumentation maintenance workflow.

## Risks
The rewrite assumes a method body has at least one child statement before insertion/replacement logic runs. It intentionally skips variadic, destructor, non-public, non-main-file, declaration-only, and implementation-only methods.

## Test/Build Signals
Signals are successful `lldb-instr` build and deterministic rewrites on sample SB methods, preferably verified by compiling the rewritten sources.
