# Research: sources/llvm-project/clang-tools-extra/clangd/LSPBinder.h

## Purpose
This header defines `LSPBinder`, a typed binding layer between clangd C++ handler methods and untyped JSON-RPC transport handlers. It centralizes JSON parse/serialization glue for incoming methods, notifications, commands, and outgoing requests/notifications.

## Important APIs/Data Structures
`LSPBinder::RawHandlers` stores string maps from method/command names to untyped callback wrappers. `RawOutgoing` abstracts untyped outbound `callMethod()` and `notify()`. Public binding templates are `method()`, `notification()`, `command()`, `outgoingMethod()`, and `outgoingNotification()`. `parse<T>()` uses `fromJSON()` and returns `llvm::Expected<T>` or `LSPError(ErrorCode::InvalidParams)`.

## Control Flow
Incoming bindings insert lambdas into the raw maps. Each lambda parses raw JSON params into the typed parameter object, replies with parse errors for methods/commands, consumes parse errors for notifications, and invokes the member handler on success. Outgoing method/notification binders return type-converting function objects; outgoing methods serialize request params, call the raw transport, then parse raw JSON replies before invoking the typed callback.

## Dependencies
The header depends on `Protocol.h` for LSP error/callback types, clangd logging/context support, `support/Function.h`, LLVM `StringMap`, `unique_function`, and JSON. It requires `fromJSON()` and JSON value construction overloads for each parameter/result type used by handlers.

## Integration Points
`ClangdLSPServer` and related LSP modules use this as the registration table for protocol entry points and commands. The raw maps are consumed by a higher-level dispatcher attached to `Transport`. Outgoing wrappers integrate with client requests such as edits or logging while keeping server code typed.

## Risks
This is template-heavy and compile-time checked only when a handler is bound; missing `fromJSON()` or serialization support yields binding/build failures. Notifications silently consume parse errors after logging, while methods/commands report them to the client. Handler object lifetimes must exceed raw handler map usage because lambdas capture raw `This*`. The outgoing method callback captures a cloned context but does not restore it, as noted by a FIXME.

## Test/Build Signals
Build tests catch most signature and serialization drift. Runtime tests should cover invalid params, command parse errors, outgoing reply parse errors, notification error logging, and correct dispatch map population for bound LSP methods.
