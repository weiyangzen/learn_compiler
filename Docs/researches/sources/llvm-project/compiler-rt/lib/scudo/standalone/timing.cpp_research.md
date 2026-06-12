# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/timing.cpp

## Purpose
This implementation file provides the RAII reporting behavior for Scudo timers and the constructors for scoped timers that start timing immediately.

## Important APIs/Data Structures
The implemented methods are `scudo::Timer::~Timer`, `scudo::ScopedTimer::ScopedTimer(TimingManager &, const char *)`, and `scudo::ScopedTimer::ScopedTimer(TimingManager &, const Timer &, const char *)`. They use `TimingManager::report`, `TimingManager::getOrCreateTimer`, `TimingManager::nest`, and `Timer::start`.

## Control Flow
When a `Timer` is destroyed, it reports itself to its manager if `Manager` is non-null. A top-level `ScopedTimer` asks the manager for a timer by name, constructs the base `Timer`, and starts timing. A nested `ScopedTimer` asks the manager to create/find a child timer under an existing timer, then starts timing.

## Dependencies
The file includes `timing.h` and lives in namespace `scudo`. The detailed data structures and formatting behavior are defined in the header and tested by `timing_test.cpp`.

## Integration Points
Allocator timing instrumentation can create scoped timers without manual stop/report calls. `timing_test.cpp` verifies that the RAII destructor and constructor paths implemented here produce the expected nested and flat timing reports.

## Risks
Because destruction triggers reporting, object lifetime and moves/copies must preserve the intended manager pointer semantics as defined in `timing.h`. A null manager suppresses reporting, which is intentional for ignored timers but risky if set accidentally.

## Test/Build Signals
Passing `timing_test.cpp` is the direct signal for this implementation. Build success confirms the out-of-line constructors and destructor match declarations in `timing.h`.
