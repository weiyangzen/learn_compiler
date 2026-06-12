# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/cycles_with_freeze_test.c

## Purpose
Verifies EBB cycle counting behavior when PMCs are explicitly frozen and unfrozen.

## Important APIs/Data Structures
Defines `ebb_callee()`, `cycles_with_freeze()`, and `main()` using EBB freeze/unfreeze helpers.

## Control Flow
The test configures a cycles EBB event, freezes counters in or around the handler, runs work, unfreezes as needed, and checks that counts reflect the intended frozen intervals.

## Dependencies
Includes `ebb.h`, stdbool, stdio, and stdlib.

## Integration Points
Exercises shared `ebb_freeze_pmcs()` and `ebb_unfreeze_pmcs()` logic from `ebb.c` under real event delivery.

## Risks
Ordering around freeze bits and EBB reset is delicate; missing barriers can allow counts to move during supposedly frozen windows.

## Test/Build Signals
Pass means counter state and EBB counts remain consistent with freeze/unfreeze expectations.
