# Research: sources/linux/include/linux/spinlock_api.h

## Purpose
This compatibility header exists solely to include `linux/spinlock.h`. It gives code that includes the historical API header the same generic spinlock declarations.

## Important APIs/Data Structures
No independent APIs or data structures are defined here. All visible symbols come from `spinlock.h`, including `spinlock_t`, `raw_spinlock_t`, `spin_lock*()`, and `raw_spin_lock*()`.

## Control Flow
The control flow is a single preprocessor include. All configuration selection, architecture dispatch, and RT/SMP/UP behavior occurs in `spinlock.h` and the headers it includes.

## Dependencies
Its only direct dependency is `linux/spinlock.h`.

## Integration Points
It integrates older include sites with the current spinlock header layout and avoids forcing every caller to include `spinlock.h` directly.

## Risks
The file can hide the fact that all real behavior is elsewhere. Any dependency or include-order issue should be debugged in `spinlock.h`, not in this wrapper.

## Test/Build Signals
The key signal is that translation units including `linux/spinlock_api.h` build identically to users of `linux/spinlock.h`. Include-what-you-use or dependency pruning should preserve this compatibility path.
