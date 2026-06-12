# Research: sources/llvm-project/lld/test/COFF/Inputs/gnu-implib-tail.s

## Purpose
Provides terminating null thunks and the DLL name string for the GNU-style import library fixture set.

## Important APIs/Data Structures
Defines zero terminators in `.idata$4` and `.idata$5`, global `__test_lib_iname` in `.idata$7`, and the DLL string `foo.dll`.

## Control Flow
After head and import members are extracted, lld sorts this tail contribution after the import entries so the INT/IAT arrays terminate correctly and the descriptor can name `foo.dll`.

## Dependencies
Depends on companion head/data/function import members and COFF `.idata$N` section ordering.

## Integration Points
Completes the GNU import library archive used by lld COFF import tests.

## Risks
Removing the null entries can make import tables overrun into adjacent data. Renaming `__test_lib_iname` breaks the head member's DLL-name relocation.

## Test/Build Signals
Expected signals are a valid import descriptor with DLL name `foo.dll` and terminated lookup/address thunk arrays.

