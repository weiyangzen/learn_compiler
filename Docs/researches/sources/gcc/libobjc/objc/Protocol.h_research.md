# Research: sources/gcc/libobjc/objc/Protocol.h

## Purpose
`objc/Protocol.h` declares the `Protocol` Objective-C class interface used by the GNU runtime. It exposes protocol objects as instances of a minimal runtime class rather than only opaque metadata records.

## Important APIs/Data Structures
The interface inherits from `Object` and declares private ivars `protocol_name`, `protocol_list`, `instance_methods`, and `class_methods`. The comment notes that traditional `Protocol` methods have been superseded by procedural APIs such as `protocol_getName`, `protocol_conformsToProtocol`, and `protocol_getMethodDescription`.

## Control Flow
The header itself has no executable flow. Its structural role is to declare the object layout expected when the runtime fixes up protocol static instances and associates them with the `Protocol` class.

## Dependencies
It depends on `Object.h` and on the internal protocol and method-description structures remaining layout-compatible with these ivars. Runtime bootstrap also depends on the existence of the `Protocol` class before deferred protocol lists can be finalized.

## Integration Points
`init.c` explicitly delays some protocol initialization until `objc_getClass("Protocol")` succeeds and then rewrites protocol objects to point at that class. `module-abi-8.h` supplies the low-level `struct objc_protocol` shape mirrored by this public interface.

## Risks
The dual existence of object-oriented `Protocol` instances and procedural protocol APIs can be confusing, especially because the header de-emphasizes the class methods. Any mismatch between the public ivar declarations and the runtime's private protocol structure would break initialization and reflection.

## Test/Build Signals
Successful runtime initialization is the best signal: deferred protocols should become classed `Protocol` objects once the class loads. Build success also requires Objective-C code to compile against the declared interface even though most practical interaction is expected to use procedural APIs.
