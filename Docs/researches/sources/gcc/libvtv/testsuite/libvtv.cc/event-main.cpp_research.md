# Research: sources/gcc/libvtv/testsuite/libvtv.cc/event-main.cpp

## Purpose
This driver checks deletion through the reference-counted `Event` wrapper. The interesting behavior is that `derefIfNotNull` calls `deref()`, which in turn deletes `this` through the `RefCounted<Event>` CRTP layer.

## Important APIs/Data Structures
- Important APIs are `derefIfNotNull`, `RefCounted<T>::deref()`, and `Event`'s virtual destructor.

## Control Flow
`main` allocates a plain `Event`, passes it to `derefIfNotNull`, and the delete occurs inside the CRTP helper after `derefBase()` returns true.

## Dependencies
It depends on `event-private.h` / `event.h`, template code generation, and virtual destruction.

## Integration Points
The file integrates the event helper headers and source files into one runtime case that exercises deletion through templated wrapper code.

## Risks
- Because the deletion is hidden behind a CRTP helper, regressions can show up as missing instrumentation on generated code rather than obvious source changes in `main`.

## Test/Build Signals
The file carries `// { dg-do run }`, so the primary signal is successful compile and execution inside the `libvtv` testsuite with virtual-table verification instrumentation enabled.
