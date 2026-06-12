# Research: sources/linux/scripts/kconfig/tests/auto_submenu/Kconfig

## Purpose
This fixture verifies automatic submenu creation when a symbol depends on the immediately preceding visible symbol.

## Important APIs/Data Structures
It defines symbols `A`, `A0`, `A0_0`, `A1`, choice members `A1_0` and `A1_1`, plus independent symbols `B` and `C`. Dependencies on `A`, `A0`, and `A1` drive menu hierarchy inference.

## Control Flow
The parser reads a flat sequence of symbols and a choice. Menu finalization should nest consecutive dependent entries under their dependency provider, recursively for `A0_0`, and should not nest non-consecutive `C`.

## Dependencies
The fixture depends on Kconfig menu finalization, prompt visibility, dependency expression handling, and choice parsing.

## Integration Points
The paired Python test runs `oldaskconfig()` and compares stdout indentation/menu order against expected output.

## Risks
Over-aggressive submenu inference could incorrectly move `C`; under-aggressive inference would leave `A0`, `A0_0`, `A1`, or the choice at the wrong level.

## Test/Build Signals
Pass signal is zero exit from `conf --oldaskconfig` and stdout containing the expected submenu layout.
