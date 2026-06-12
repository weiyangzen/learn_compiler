# Research: sources/llvm-project/compiler-rt/lib/fuzzer/FuzzerDefs.h

## Purpose
This header supplies libFuzzer's core type aliases, forward declarations, global interfaces, and tiny utility templates. It is a low-level include used to reduce coupling among most libFuzzer components.

## Important APIs and Data Structures
It defines `Min` and `Max` templates, forward declarations for core classes such as `Random`, `Dictionary`, `MutationDispatcher`, `InputCorpus`, `InputInfo`, and `ExternalFunctions`, plus aliases `Unit`, `UnitVector`, and `UserCallback`. It declares `FuzzerDriver`, extra-counter APIs, `RunningUserCallback`, and the global external-function table `EF`.

## Control Flow
There is no implementation control flow in the header except inline `Min`/`Max`. It establishes function signatures and shared names consumed by implementation files.

## Dependencies
The header uses standard C/C++ headers for assertions, sizes, integers, memory, sets, strings, and vectors. It intentionally avoids heavier libFuzzer headers to keep it usable from broadly shared code.

## Integration Points
Nearly every libFuzzer source includes `FuzzerDefs.h` directly or indirectly. `FuzzerDriver.cpp` defines the global `EF`, platform extra-counter files implement the counter declarations, and `FuzzerMain.cpp` or embedders call `FuzzerDriver` through the declared callback type.

## Risks
Because this file is widely included, adding heavyweight dependencies or concrete class definitions can increase rebuild scope and create include cycles. The global `EF` pointer is initialized during driver startup, so code running before `main` must not assume it is available.

## Test and Build Signals
Signals are clean compilation across all libFuzzer translation units, correct linkage of `FuzzerDriver`, `ExtraCounters*`, and `RunningUserCallback`, and absence of initialization-order failures involving `EF`.
