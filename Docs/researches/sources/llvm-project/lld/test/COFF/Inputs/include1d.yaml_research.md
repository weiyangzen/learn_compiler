# Research: sources/llvm-project/lld/test/COFF/Inputs/include1d.yaml

## Purpose
Companion include test object defining external symbol `baz` without a directive section. It gives the include test set a second leaf symbol distinct from `bar`.

## Important APIs/Data Structures
Defines AMD64 `.text` and symbols `.text` and `baz`.

## Control Flow
The object is inert until included by archive or directive mechanics, after which `baz` becomes available to the linker output or symbol-table checks.

## Dependencies
Depends on the same COFF object and archive handling as the rest of the include1 fixture set.

## Integration Points
Used with include1a/b/c to validate selective member inclusion and directive reachability.

## Risks
Because it is structurally similar to include1c, accidental symbol or file swaps can make tests pass for the wrong reason unless exact symbol names are checked.

## Test/Build Signals
Expected test signal is the presence or absence of `baz` according to the include path being tested.

