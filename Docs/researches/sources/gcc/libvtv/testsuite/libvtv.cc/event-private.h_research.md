# Research: sources/gcc/libvtv/testsuite/libvtv.cc/event-private.h

## Purpose
This header declares `PrivateEvent`, a simple derived class used to force the event hierarchy through an extra polymorphic layer in separate source files.

## Important APIs/Data Structures
- The only data structure is `class PrivateEvent : public Event` with an out-of-line constructor and destructor.

## Control Flow
There is no runtime control flow in the header itself; it only establishes the derived type shape that the corresponding `.cpp` file materializes.

## Dependencies
It depends on `event.h` for the base class and inherited CRTP deletion path.

## Integration Points
The header is included by `event-main.cpp` and `event-private.cpp`, so it is part of the multi-TU event regression shape.

## Risks
- As a thin declaration-only file, it is easy to underestimate its role in forcing extra vtable-map symbols into the build.

## Test/Build Signals
The file has no standalone driver. Its practical signal is successful compilation and linkage as a helper translation unit or header in the companion testcase.
