# Research: sources/llvm-project/lldb/include/lldb/Utility/Predicate.h

## Purpose
`Predicate` is a thread-safe value wrapper with condition-variable waiting and configurable broadcast behavior. LLDB uses it for event receipts and state-style synchronization.

## Important APIs/Data Structures
`PredicateBroadcastType` describes when waiters should be notified: never, always, on change, or on change to/from specific values. `template <class T> class Predicate` stores `T m_value`, a mutex, and condition variable. It exposes `GetValue`, `SetValue`, `WaitFor`, `WaitForValueEqualTo`, `WaitForValueNotEqualTo`, and internal `Broadcast` logic.

## Control Flow
Writers call `SetValue`, which takes the mutex, records the old value, updates `m_value`, and broadcasts according to the requested policy. Readers call `WaitFor` with a predicate lambda or convenience equality helpers; wait paths use the timeout abstraction and return optional values when satisfied.

## Dependencies
The header depends on `Timeout`, LLDB defines, standard cstdint, ctime, condition_variable, mutex, and optional.

## Integration Points
`EventDataReceipt` uses `Predicate<bool>` to let a sender wait until an event is removed/received. Similar synchronization patterns can use it wherever LLDB needs simple state waiting without a larger event object.

## Risks
Incorrect broadcast type can cause missed wakeups or unnecessary wakeups. Wait predicates must tolerate spurious wakeups. The stored type `T` must be copyable and comparable for the convenience helpers. Holding callbacks or expensive work under the mutex would be problematic, though this header keeps operations simple.

## Test/Build Signals
Tests should cover each broadcast mode, timeout expiration, immediate satisfaction, spurious wake tolerance, and multi-waiter notification. Build failures affect event receipt and state synchronization users.
