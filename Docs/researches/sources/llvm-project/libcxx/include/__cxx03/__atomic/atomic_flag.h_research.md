# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/atomic_flag.h

## Purpose
`atomic_flag.h` implements `std::atomic_flag` and its C-style helper functions for test, test-and-set, clear, wait, and notification.

## Important APIs/Data Structures
The `atomic_flag` struct owns `__cxx_atomic_impl<_LIBCPP_ATOMIC_FLAG_TYPE>`. Member APIs include `test`, `test_and_set`, `clear`, `wait`, `notify_one`, and `notify_all`; free APIs mirror those names with explicit and default memory-order forms.

## Control Flow
`test` loads the flag value, `test_and_set` exchanges true, and `clear` stores false. Wait delegates to `__atomic_wait`, while notifications delegate to `__atomic_notify_one/all`. `__atomic_waitable_traits<atomic_flag>` supplies load and contention-address operations to the generic wait layer.

## Dependencies
It depends on atomic sync support, `cxx_atomic_impl`, memory-order definitions, config, and the platform-selected atomic flag storage type.

## Integration Points
The header is included by `<atomic>` and is the lock-free flag primitive used for low-level spin and one-bit synchronization patterns. Its waitable trait connects it to the same sync backend as `atomic<T>`.

## Risks
Memory-order validity is caller-sensitive, especially for `clear`. Deprecated attributes on some sync APIs must match standard/version policy. The contention address must match the flag's storage to avoid missed notifications.

## Test/Build Signals
Build signals include member and free-function overload resolution for volatile and non-volatile flags. Test signals include initial state handling, exchange return values, clear visibility, wait blocking/unblocking, and notify-one/all behavior.
