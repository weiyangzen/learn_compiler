# Research: sources/gcc/libobjc/objc/Object.h

## Purpose
`objc/Object.h` declares the GNU runtime's minimal root class `Object`. It provides the smallest class surface needed for the runtime-shipped classes and for code that wants a basic root class without a higher-level foundation library.

## Important APIs/Data Structures
The interface declares one ivar, `Class isa`, and two methods, `-class` and `-isEqual:`. The surrounding comments emphasize that Objective-C supports multiple root classes and that external libraries such as GNUstep Base are expected to provide richer roots like `NSObject`.

## Control Flow
There is no implementation logic in the header. Semantically, instances carry only the `isa` pointer overhead, and callers can ask for the class object or compare for equality through the declared methods.

## Dependencies
It depends on `objc.h` for `Class`, `id`, and `BOOL`. The actual implementations and the low-level representation tie back to `struct objc_object` and `struct objc_class` from the runtime metadata headers.

## Integration Points
`init.c` waits for the `Object` class before resolving class links and before sending deferred `+load` messages, making this class central to runtime bootstrap. `Protocol.h` and `NXConstStr.h` both inherit from `Object` in the listed public interface set.

## Risks
The header explicitly warns that `Object` is intentionally minimal and not a substitute for a full foundation root class. Code that assumes Cocoa- or GNUstep-style root-class behavior will encounter compatibility gaps even though the runtime bootstrap path relies on `Object` existing.

## Test/Build Signals
A correct build exposes `Object` as a usable Objective-C interface and keeps its low-level layout compatible with the runtime's class/object metadata. Runtime success is visible when `Object` can anchor class resolution and `+load` ordering during module initialization.
