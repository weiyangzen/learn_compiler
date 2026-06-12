# Research: sources/linux/arch/s390/lib/test_modules.c

## Purpose
This file defines a KUnit test that checks whether s390 module loading correctly resolves a very large number of relocations against exported vmlinux symbols.

## Important APIs/Data Structures
Its core test case is `test_modules_many_vmlinux_relocs()`, which expands `REPEAT_10000(CALL_RETURN)` from `test_modules.h` to call 10,000 helper functions and sum their results.

## Control Flow
The test invokes every generated helper, accumulates the return values, and asserts that the total equals `49995000`. That expected sum simultaneously validates that every relocation resolved to the right helper implementation.

## Dependencies
It depends on KUnit, module support, and the giant declaration macro set in `test_modules.h` plus actual helper definitions/exported symbols in `test_modules_helpers.c`.

## Integration Points
The local Makefile builds this suite under `CONFIG_S390_MODULES_SANITY_TEST`. It specifically validates loader/linker behavior rather than generic algorithmic logic.

## Risks
The test is narrow but useful: it targets relocation scale, not arbitrary module semantics. If symbol generation macros drift between header and helper source, failures would surface here.

## Test/Build Signals
This file is a direct test artifact. Passing KUnit execution under the relevant config is the primary signal that high-relocation-count modules load correctly on s390.
