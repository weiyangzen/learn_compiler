# Research: sources/gcc/libobjc/nil_method.c

## Purpose
`nil_method.c` supplies the placeholder implementation used when a message is sent to `nil`. Its job is to provide a callable IMP of broad enough shape that compiler-generated message sends can safely invoke it regardless of the original method signature.

## Important APIs/Data Structures
The file exports a single symbol, `nil_method(id receiver, SEL op)`, returning `id`. It intentionally ignores the selector and any extra call-site arguments, relying on C ABI permissiveness for additional unused arguments.

## Control Flow
The function simply returns `receiver`, which for nil sends means it returns `nil`. There is no branching, allocation, or state mutation.

## Dependencies
Dependencies are minimal: `objc-private/common.h` and `objc/objc.h` provide the base Objective-C types. The file is otherwise self-contained.

## Integration Points
`objc/message.h` documents that `objc_msg_lookup` returns a do-nothing function when the receiver is `NULL`, and this file provides that implementation. It therefore forms part of the runtime guarantee that messaging `nil` is safe and yields zero-like results.

## Risks
This implementation depends on ABI conventions that tolerate ignored extra arguments and a generic return path. That is conventional for Objective-C nil messaging, but it still means unusual non-object return types rely on the caller/compiler-side casting and calling convention remaining compatible with this stub.

## Test/Build Signals
A correct build only needs this symbol to link into the messaging subsystem. Runtime verification is simple: nil message sends must not crash and should resolve through a callable IMP that leaves program state unchanged.
