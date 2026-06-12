# Research: sources/llvm-project/libcxx/include/__atomic/atomic_waitable_traits.h

## Purpose
Defines the trait protocol that marks types as usable with the generic atomic wait/notify backend.

## Important APIs/Data Structures
Provides primary `__atomic_waitable_traits`, the `__atomic_waitable` concept/constant expression, and `__has_native_atomic_wait` capability logic for value types. Specializations in `atomic.h`, `atomic_ref.h`, and `atomic_flag.h` provide `__value_type`, `__atomic_load`, and `__atomic_contention_address`.

## Control Flow
Generic wait code statically checks that a type is waitable, then uses the trait to load the current value and identify the address on which waits and notifications should synchronize. Native wait eligibility is selected at compile time from value size/type properties and platform configuration.

## Dependencies
Depends on config, type traits/concepts, and atomic contention support definitions.

## Integration Points
This is the handshake layer between waitable atomic types and `atomic_sync.h`/`atomic_sync_timed.h`. Adding a new waitable atomic wrapper requires specializing this trait correctly.

## Risks
A wrong contention address can cause missed notifications or unrelated wakeups. Load order handling must be delegated correctly. Native wait eligibility must match platform ABI support.

## Test/Build Signals
Compile tests should verify trait satisfaction for atomic, atomic_ref, and atomic_flag, rejection for non-waitable types, and correct native wait path selection for supported sizes.
