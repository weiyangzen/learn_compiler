# Research: sources/llvm-project/lld/test/COFF/Inputs/locally-imported-imp.s

## Purpose
Provides the imported-reference side of a local import test by issuing a call through `__imp_f`.

## Important APIs/Data Structures
Contains `.text` and a `call __imp_f` instruction.

## Control Flow
The assembler emits an undefined reference to `__imp_f`. lld must decide whether that reference can be satisfied by local symbol `f`, an import library, or should remain an error depending on test options.

## Dependencies
Depends on COFF relocation generation for calls and lld's import-name handling for `__imp_` prefixed symbols.

## Integration Points
Used with `locally-imported-def.s` in tests covering locally imported symbols and import thunk synthesis.

## Risks
Instruction encoding and relocation kind depend on architecture. Changing to a direct `call f` would no longer exercise import-pointer semantics.

## Test/Build Signals
Validation checks the expected import/local resolution result and absence or presence of an unresolved `__imp_f` diagnostic.

