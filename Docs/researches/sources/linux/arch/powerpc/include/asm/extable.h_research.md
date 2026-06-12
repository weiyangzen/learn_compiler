# Research: sources/linux/arch/powerpc/include/asm/extable.h

## Purpose
Defines the PowerPC exception-table entry format and assembly helper used for fault fixups.

## Important APIs/data structures
`struct exception_table_entry` contains relative `insn` and `fixup` offsets. `extable_fixup()` converts the stored relative fixup into an absolute address. `EX_TABLE(_fault, _target)` emits a relative exception-table pair in assembly.

## Control flow
Fault-tolerant assembly emits `EX_TABLE` metadata next to instructions that may trap. Exception lookup code later resolves the relative fixup address with `extable_fixup()` and resumes execution at the designated handler.

## Dependencies
Self-contained aside from the `stringify_in_c` macro expected by assembly users.

## Integration points
Used by uaccess, copy routines, and other low-level code that needs recoverable faults.

## Risks
The relative format assumes fixup tables live after the code they describe. If section placement changes, the encoding contract must still hold.

## Test/build signals
Build signals include successful assembly/linking of exception tables. Runtime confidence comes from correct fault recovery in uaccess and similar paths.
