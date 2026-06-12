# Research: sources/linux/scripts/kconfig/tests/transitional/Kconfig

## Purpose
This fixture tests valid transitional symbols used to migrate old config names to new ones across all Kconfig scalar types.

## Important APIs/Data Structures
It defines `MODULES`, paired `NEW_*` and `OLD_*` symbols for bool, tristate, string, hex, and int, precedence pairs, `OLD_WITH_HELP`, disabled value cases, conditional default cases, and `REGULAR_OPTION`. Old symbols are hidden and marked `transitional`; new symbols default from them.

## Control Flow
During olddefconfig/oldconfig, old user values should seed new symbols through defaults without writing old symbols back out. Explicit new values should take precedence. Conditional defaults should not suppress prompting when their condition evaluates to no.

## Dependencies
It depends on parser `transitional` support, `sym_calc_value()` transitional default migration, config read/write handling, and prompt logic.

## Integration Points
The paired Python test uses an initial config and expected output to validate migration behavior.

## Risks
Transitional symbols are intentionally write-suppressed; regressions can leak old names into `.config` or fail to migrate user values.

## Test/Build Signals
Pass signal is expected generated config after `olddefconfig` and expected stdout behavior from `oldconfig`.
