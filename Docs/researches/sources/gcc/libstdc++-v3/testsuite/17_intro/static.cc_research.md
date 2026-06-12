# Research: sources/gcc/libstdc++-v3/testsuite/17_intro/static.cc

## Purpose
This run test checks that a statically linked libstdc++ binary using locale and iostream facilities can be built and executed successfully.

## Important APIs/Data Structures
The file exercises `std::locale::classic()` and `std::cout` in `main()`. Those are chosen because locale/iostream code paths are common failure points for static linkage regressions.

## Control Flow
The program constructs a locale object, prints a message, and exits. The important behavior is that both link and run succeed under `-static-libstdc++`.

## Dependencies
Dependencies are static libstdc++ availability, locale and iostream runtime pieces, and target-specific warning pruning for AIX.

## Integration Points
It integrates with static deployment scenarios and guards against missing objects or initialization failures in statically linked libstdc++ programs.

## Risks
This is a smoke test, not exhaustive runtime coverage. It proves the linkage mode works for representative facilities but not every library subsystem.

## Test/Build Signals
Run test with static-link options: // { dg-do run { target c++11 } }; // { dg-require-static-libstdcxx "" }; // { dg-options "-static-libstdc++" }.
