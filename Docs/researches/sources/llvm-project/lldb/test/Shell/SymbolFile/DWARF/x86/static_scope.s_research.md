# Research: sources/llvm-project/lldb/test/Shell/SymbolFile/DWARF/x86/static_scope.s

## Purpose
This hand-authored DWARF test validates LLDB handling of static-scope variables and location/name resolution from custom debug sections.

## Important APIs/data structures
The assembly emits code/data plus detailed `.debug_*` sections describing compile units, lexical scopes, subprograms, variables, and static storage locations.

## Control flow
The RUN lines assemble and link the object, then use LLDB or `lldb-test` queries to inspect variables/functions against the encoded scopes.

## Dependencies
It depends on x86 assembly support, `llvm-mc`, likely `ld.lld`, `%lldb` or `lldb-test`, and `FileCheck`.

## Integration points
It probes `SymbolFileDWARF` scope construction, static variable lookup, location expression evaluation, and nested lexical-block ownership.

## Risks
Because scopes and DIE offsets are manually encoded, parser changes can break assumptions about lexical ownership or static-variable visibility. The main behavioral risk is leaking static locals into unrelated scopes or hiding valid ones.

## Test/build signals
Passing checks are tied to the file's RUN/FileCheck directives and should show variables resolved only in their intended static/lexical contexts.
