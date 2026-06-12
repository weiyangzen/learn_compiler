# Research: sources/llvm-project/bolt/test/X86/Inputs/dwarf4-types-helper.s

## Purpose
This helper fixture provides DWARF v4 `.debug_types` coverage for `Foo2a` and `Foo3` in a small `foo()` translation unit. It complements main-side type fixtures by adding different type signatures and local variables in another CU.

## Important APIs/Data Structures
The executable symbol is `_Z3foov`. The type units are `.debug_types` COMDAT sections with signatures `1175092228111723119` and `-5451594423976726044`. The normal CU contains a `foo` subprogram, local variables representing `Foo2a` and `Foo3`, an `int` base type, and declaration DIEs that point at the type units with `DW_AT_signature`.

## Control Flow
`foo()` sets up a stack frame, writes zero to `%eax`, and returns. Debug-info flow defines the two structure type units, then the CU references them from local variables. The structures encode `char *` members and fixed data-member offsets.

## Dependencies
The fixture depends on DWARF v4 `.debug_types` section groups, standard `.debug_info` references, `.debug_str` strings, and `.debug_line` source mapping. It also depends on C++ ABI symbol naming for `_Z3foov`.

## Integration Points
BOLT uses this kind of helper to test multi-CU type-unit preservation and type signature lookup across linked objects. It integrates with relocation of the `foo` address range, preservation of local variables, and COMDAT type-unit handling.

## Risks
The signed display of the second signature can be confusing because the COMDAT group key is the equivalent unsigned value. Edits to member layout must update the semantic type signature if the fixture is meant to remain realistic. If `.debug_types` is dropped or reordered incorrectly, variables in this CU lose concrete type resolution.

## Test/Build Signals
Successful assembly and `llvm-dwarfdump --debug-types` showing two helper type units are the main signals. Post-BOLT debug output should still show `_Z3foov`, locals `f` and `f2`, and resolvable `Foo2a`/`Foo3` signatures.
