# Research: sources/linux/arch/s390/lib/test_modules.h

## Purpose
This header generates declarations for 10,000 helper functions used by the s390 module relocation sanity tests.

## Important APIs/Data Structures
Its important structures are really preprocessor macros: `__REPEAT_10000_3`, `__REPEAT_10000_2`, `__REPEAT_10000_1`, and `REPEAT_10000(f)`. `DECLARE_RETURN(i)` uses those macros to declare `test_modules_return_<i>()` for every index from 0 to 9999.

## Control Flow
There is no runtime control flow. The preprocessor recursively expands decimal suffixes to synthesize a large symbol set at compile time.

## Dependencies
It depends only on the C preprocessor and consistent use by both the test file and helper-definition file.

## Integration Points
`test_modules.c` uses `REPEAT_10000(CALL_RETURN)` to call every symbol, while `test_modules_helpers.c` uses the same expansion pattern to define and export those symbols.

## Risks
Preprocessor-heavy generation can be brittle and hard to inspect. Any inconsistency between the declaration and definition side would create link failures or incomplete relocation coverage.

## Test/Build Signals
Successful preprocessing, compilation, and linking of the module sanity test and helpers is the build signal; passing the KUnit sum check is the runtime signal.
