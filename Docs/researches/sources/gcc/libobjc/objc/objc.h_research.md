# Research: sources/gcc/libobjc/objc/objc.h

## Purpose
`objc/objc.h` defines the foundational Objective-C types and constants that all higher-level GNU runtime headers build upon. It is the base public contract for selectors, classes, objects, methods, booleans, and `nil`/`Nil`.

## Important APIs/Data Structures
The file defines `BOOL`, `YES`, `NO`, `SEL`, `Class`, `id`, `IMP`, `nil`, `Nil`, the compatibility macro `__GNU_LIBOBJC__`, and the conditional `Protocol` typedef or forward declaration. The embedded `struct objc_object` exposes only the leading `class_pointer` field of an object.

## Control Flow
There is no executable control flow; the header is entirely type and macro definitions. Its semantic flow is that public APIs such as `objc/message.h`, `objc/objc-exception.h`, and `objc/objc-sync.h` layer on top of these base definitions.

## Dependencies
It depends on `<stddef.h>` and the Objective-C language mode when `@class Protocol` is used. Everything else in the listed public and private headers assumes these types have been established first.

## Integration Points
`module-abi-8.h` expands these opaque types into concrete runtime metadata structures, while public headers reuse them to describe messaging, exceptions, synchronization, and the minimal runtime classes. `init.c` and the rest of the runtime ultimately manipulate the concrete objects whose public façade starts here.

## Risks
The file documents compatibility differences from Apple/NeXT, notably `BOOL` as `unsigned char` and the placement of some runtime APIs outside this header. Code that assumes Apple-specific definitions or a different `BOOL` representation can miscompile or behave incorrectly.

## Test/Build Signals
Build success means every public header can include this file and agree on the base types. Runtime confidence comes from higher-level APIs and metadata structures remaining layout-compatible with the opaque definitions declared here, especially the leading `class_pointer` field in `id`.
