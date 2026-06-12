# Research: sources/gcc/libobjc/objc/message.h

## Purpose
`objc/message.h` declares the low-level GNU Objective-C messaging API used by compiler-generated method calls. It documents how the runtime turns a receiver/selector pair into a callable IMP and how `super` dispatch and forwarding hooks are represented.

## Important APIs/Data Structures
The major APIs are `objc_msg_lookup`, `objc_msg_lookup_super`, and the forwarding hooks `__objc_msg_forward` and `__objc_msg_forward2`. The key data structure is `struct objc_super { id self; Class super_class; }`, which the compiler uses for `[super ...]` calls.

## Control Flow
The documented flow is: compiler-generated code asks `objc_msg_lookup` for an IMP, casts it to the needed function type, and invokes it. If the receiver is `NULL`, the runtime must return a safe do-nothing IMP; if the method is missing, the runtime may attempt dynamic resolution and then fall back to a forwarding function, with `__objc_msg_forward2` taking precedence over `__objc_msg_forward` when both are installed.

## Dependencies
This header depends on `objc.h` for base types and on `objc-decls.h` for import/export decoration. The documented semantics also depend on the runtime symbols implemented elsewhere, such as `nil_method` and the message lookup engine.

## Integration Points
`nil_method.c` provides the nil-send fallback described here, and `libobjc.def` exports the primary messaging entry points for Windows builds. The selector infrastructure in `objc-private/selector.h` and the class metadata in `module-abi-8.h` are the lower-level data sources that make these lookups work.

## Risks
This API is intentionally low-level and differs substantially from Apple/NeXT messaging internals, especially around forwarding. Any mismatch between compiler-generated calling conventions and the returned IMP shape can cause hard crashes, which is why the nil and forwarding guarantees documented here are critical.

## Test/Build Signals
A correct build exports these symbols and lets Objective-C code compile method sends and `super` sends against them. Runtime success means ordinary message dispatch, nil messaging, dynamic resolution retries, and forwarding fallbacks all yield callable IMPs rather than nulls or incompatible function pointers.
