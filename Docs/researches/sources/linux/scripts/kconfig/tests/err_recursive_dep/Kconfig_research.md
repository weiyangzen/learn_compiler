# Research: sources/linux/scripts/kconfig/tests/err_recursive_dep/Kconfig

## Purpose
This fixture intentionally creates recursive Kconfig dependencies that must be diagnosed as errors.

## Important APIs/Data Structures
It includes direct self-dependency `A`, self-select `B`, mutual dependency `C1`/`C2`, mixed depend/select `D1`/`D2`, mixed depend/imply `E1`/`E2`, default/property recursion `F1`/`F2`, and a menu depending on contained symbol `G`.

## Control Flow
Parser finalization calls recursive dependency checks over symbols, reverse dependencies, implied dependencies, defaults, properties, and menu visibility. Each pattern contributes to expected stderr diagnostics.

## Dependencies
It depends on `sym_check_deps()` and expression recursion detection.

## Integration Points
The paired test runs `oldaskconfig()` and expects failure plus matching stderr.

## Risks
Diagnostics can change when dependency printing changes. Missing one recursion path could allow invalid Kconfig to proceed.

## Test/Build Signals
Pass signal is nonzero/exit 1 behavior and stderr containing the expected recursive dependency report.
