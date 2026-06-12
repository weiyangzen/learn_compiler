# Research: sources/linux/kernel/kallsyms_selftest.h

## Purpose
`kallsyms_selftest.h` declares the externally visible variables and functions used by the kallsyms selftest as known lookup targets.

## Important APIs/Data Structures
- `kallsyms_test_var_bss` and `kallsyms_test_var_data` are global data-symbol fixtures.
- `kallsyms_test_func()` and `kallsyms_test_func_weak()` are function-symbol fixtures.

## Control Flow
The header contains no executable logic. It lets the selftest define and reference named symbols in a way that ensures the compiler/linker expose the expected non-static fixtures.

## Dependencies
- Includes `linux/types.h`, though the declarations themselves do not require complex types.
- Paired with definitions in `kallsyms_selftest.c`.

## Integration Points
- Included by `kallsyms_selftest.c`.
- Provides stable symbol names that `kallsyms_lookup_name()` and iteration APIs should find.

## Risks
- If declarations diverge from the selftest definitions, the build fails or lookup expectations become invalid.
- These symbols are test-only fixtures; production code should not depend on them.

## Test/Build Signals
- Link success confirms the definitions exist.
- Kallsyms selftest success confirms the declared global symbols are visible through kallsyms as expected.
