# Research: sources/gcc/libvtv/testsuite/libvtv.cc/event.h

## Purpose
This header defines the reference-counted polymorphic event base used by the event testcase. The key idea is that `RefCounted<T>::deref()` conditionally executes `delete static_cast<T*>(this)`, which exercises virtual destruction through CRTP-generated code rather than through a handwritten base pointer.

## Important APIs/Data Structures
- Important types are `RefCountedBase`, `RefCounted<T>`, and `Event`.
- `derefBase()` acts as the policy hook that decides whether deletion should happen; in this testcase it always returns true.

## Control Flow
`RefCounted<T>::deref()` calls `derefBase()`, and when true it deletes the derived object. `Event` then provides the actual polymorphic type with a virtual destructor.

## Dependencies
It depends on templates, inheritance, and compiler-emitted VTV checks around the synthesized delete expression.

## Integration Points
This header is the center of the event testcase cluster: `event-main.cpp` drives the deletion path, while `event-defintions.cpp` and `event-private.cpp` provide out-of-line class materialization.

## Risks
- Because `delete static_cast<T*>(this)` is embedded in a header template, instrumentation bugs can be template-instantiation-specific and hard to notice from the out-of-line source files alone.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
