# Research: sources/llvm-project/lld/test/COFF/Inputs/include1b.yaml

## Purpose
Companion include test object defining external symbol `foo` and carrying a `.drectve` section. It helps exercise nested or chained inclusion through linker directives.

## Important APIs/Data Structures
Defines AMD64 `.text` and `.drectve` sections plus symbols `.text` and `foo`.

## Control Flow
When selected by a directive or archive extraction, lld consumes this object's directive payload and makes `foo` available for symbol resolution or later checks.

## Dependencies
Depends on directive parsing, COFF symbol table handling, and companion include fixture files.

## Integration Points
Used with include1a/c/d fixtures to validate that lld processes directives from included objects in the correct order.

## Risks
Changing the `foo` name or directive bytes can break the inclusion chain while leaving the object syntactically valid.

## Test/Build Signals
Tests should show `foo` present/resolved when the inclusion path reaches this object and absent when it should not.

