# Research: sources/llvm-project/lld/test/COFF/stdcall-alias.s

## Purpose
Ensures MinGW stdcall alias resolution works when decorated aliases are introduced during lazy `/start-lib` member loading.

## Important APIs/Data Structures
`split-file`, `llvm-mc`, `lld-link -lldmingw`, `-start-lib`, `.weak_anti_dep`, `.set`, and stdcall-decorated symbols such as `_func@4`.

## Control Flow
The test builds one object that references `_func@4` and one lazy library object defining `_func` plus anti-dependency aliases. The DLL link must succeed.

## Dependencies
Depends on i686 MinGW COFF name decoration, weak alias handling, and lazy object symbol-table updates.

## Integration Points
Covers symbol resolution where aliases are discovered after a lazy member is loaded to satisfy an undecorated/decorated relationship.

## Risks
Missing late alias insertion can leave stdcall references unresolved or make lazy symbol bookkeeping inconsistent.

## Test/Build Signals
Successful `lld-link -dll -noentry ... -start-lib ... -lldmingw` is the test signal.
