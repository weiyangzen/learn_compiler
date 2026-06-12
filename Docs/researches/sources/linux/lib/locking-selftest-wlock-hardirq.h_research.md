# Research: sources/linux/lib/locking-selftest-wlock-hardirq.h

## Purpose
This two-line include fragment composes write-lock rwlock tests under hardirq context for the lockdep selftest template machinery.

## Important APIs/Data Structures
- Includes `locking-selftest-wlock.h` to select the lock primitive macros.
- Includes `locking-selftest-hardirq.h` to select the interrupt-context macros.
- Exports no functions or data structures; the API is the resulting macro environment.

## Control Flow
- The preprocessor expands the lock-primitive header first, then the IRQ-context header.
- Subsequent template code in `locking-selftest.c` sees both sets of macro definitions.
- There is no standalone runtime control flow.

## Dependencies
- Depends on `locking-selftest-wlock.h`, `locking-selftest-hardirq.h`, and the helper symbols defined in `locking-selftest.c`.
- Relies on include order because later headers can undefine and redefine generic names.

## Integration Points
- Used by `locking-selftest.c` to generate hardirq/softirq variants without duplicating template bodies.
- Integrates a lock flavor with an IRQ state model for lockdep validation scenarios.

## Risks
- Swapping include order or changing either component header changes generated test behavior.
- Because the fragment is tiny, missing failures usually appear later in generated functions rather than at this file.
- It should remain scoped to the locking selftest and not become a public include.

## Test/Build Signals
- Build signal: `locking-selftest.c` compiles all generated variants.
- Runtime signal: lockdep selftest logs include the corresponding hardirq or softirq lock scenario results.
