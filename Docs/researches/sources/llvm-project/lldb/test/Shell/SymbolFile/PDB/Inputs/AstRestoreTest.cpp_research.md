# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/PDB/Inputs/AstRestoreTest.cpp

## Purpose
Input fixture for PDB AST restoration tests covering namespaces, anonymous namespaces, enums, classes, inheritance, inner classes, templates, and static methods.

## Important APIs/Data Structures
Defines nested namespaces `N0::N1`, anonymous namespace declarations, `Enum`, `ScopedEnum`, `Base`, derived `Class`, `Inner`, and a template invoking `T::StaticFunc`.

## Control Flow
`main` calls `foo`, which instantiates the template path and forces the relevant declarations into debug info for later AST restoration.

## Dependencies
Depends only on C++ compilation under the PDB-producing parent test.

## Integration Points
Feeds PDB tests that compare LLDB clang AST reconstruction for scoped declarations and template-instantiated references.

## Risks
Small source edits can change which declarations are emitted. Template and anonymous namespace naming are particularly sensitive in AST dumps.

## Test/Build Signals
No local RUN lines; successful parent tests observe restored AST declarations from the generated PDB.
