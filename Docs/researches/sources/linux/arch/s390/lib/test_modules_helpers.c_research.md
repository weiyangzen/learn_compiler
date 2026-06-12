# Research: sources/linux/arch/s390/lib/test_modules_helpers.c

## Purpose
This file defines and exports the 10,000 helper functions used by the s390 module relocation sanity test.

## Important APIs/Data Structures
The single key macro is `DEFINE_RETURN(i)`, which creates `test_modules_return_<i>()` returning `1<i> - 10000` and exports it with `EXPORT_SYMBOL_GPL`. `REPEAT_10000(DEFINE_RETURN)` expands that across the full symbol set.

## Control Flow
There is no interesting internal control flow: each generated function returns a constant, and the translation unit’s real role is to manufacture a large export table.

## Dependencies
It depends on `test_modules.h` for the expansion pattern and on symbol export infrastructure.

## Integration Points
These exports are what `test_modules.c` relocates against from the module side, making this file the provider half of the relocation stress test.

## Risks
The generated functions are simple, so the main risk is build-system or macro drift that changes the exported symbol set and weakens the relocation-count test.

## Test/Build Signals
Compilation and symbol export under `CONFIG_S390_MODULES_SANITY_TEST_HELPERS`, followed by a passing `test_modules.c` KUnit run, validates this file’s intended role.
