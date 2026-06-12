# Research: sources/llvm-project/lld/test/ELF/corrupted-version-reference.s

## Purpose
Validates diagnostics for a shared object with corrupt version definition indexes referenced by a MIPS executable.

## Important APIs/Data Structures
Uses MIPS64 code referencing `__cxa_finalize` and the prebuilt corrupt DSO `Inputs/corrupt-version-reference.so`.

## Control Flow
The object is assembled for `mips64-unknown-freebsd` and linked against the corrupt DSO under `not ld.lld`. FileCheck requires out-of-bounds version index errors for two symbols.

## Dependencies
Requires MIPS support, `llvm-mc`, `ld.lld`, and `FileCheck`; companion input is `Inputs/corrupt-version-reference.so`.

## Integration Points
Covers shared-object version table validation and diagnostic emission while resolving dynamic symbols.

## Risks
Unchecked corrupt version indexes can cause out-of-bounds reads or misleading undefined/versioned symbol behavior.

## Test/Build Signals
Errors identify version definition indexes 9 and 0 as out of bounds and name the corrupt shared object.
