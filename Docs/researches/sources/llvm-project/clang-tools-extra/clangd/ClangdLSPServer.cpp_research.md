# Research: sources/llvm-project/clang-tools-extra/clangd/ClangdLSPServer.cpp

## Purpose

`ClangdLSPServer.cpp` implements the Language Server Protocol adapter around `ClangdServer`. It translates incoming JSON-RPC/LSP calls into typed clangd server operations, translates clangd results back into protocol objects, negotiates client capabilities during `initialize`, and owns the LSP-side lifecycle state that is not part of the core language engine.

The file is also responsible for outbound client interactions such as `workspace/applyEdit`, diagnostics publication, file status notifications, inactive region notifications, background-index progress, semantic-token refresh requests, and memory/profile notifications.

## Important APIs/Data Structures

- `ClangdLSPServer::MessageHandler`: `Transport::MessageHandler` implementation that dispatches notifications, calls, and replies. It installs request contexts, cancellation state, tracing spans, logging, and `ReplyOnce` enforcement for each incoming call.
- `ClangdLSPServer::onInitialize`: performs capability negotiation, creates the compilation database overlay, optional modules builder, and the underlying `ClangdServer`, binds LSP methods, and returns server capabilities.
- `LSPBinder` usage: binds incoming methods/notifications/commands and outgoing calls/notifications. `initialize` is bound in the constructor; most other methods are bound after initialization once client capabilities are known.
- `ApplyFixCommand`, `ApplyTweakCommand`, `ApplyRenameCommand`: clangd command identifiers used by code actions and `workspace/executeCommand`.
- Diagnostic mapping state:
  - `DiagRefMap`: maps LSP diagnostics back to `ClangdServer::DiagRef` using range and message keys.
  - `getDiagRef`: recovers clangd diagnostics from code action request diagnostics.
- Semantic-token state:
  - `LastSemanticTokens`: last full token response per file, used to compute delta responses.
  - `increment`: advances result IDs as numeric strings.
- Background progress state:
  - `BackgroundIndexProgressState`
  - `PendingBackgroundIndexProgress`
  - `BackgroundIndexSkipCreate`

## Control Flow

Startup begins in the constructor, which stores options, captures the background context, builds a `MessageHandler`, initializes default supported symbol/completion kinds, optionally converts a config provider into a server context provider, and binds only `initialize`.

`run()` enters `Transp.loop(*MsgHandler)` and returns true only when the transport exits without error and a `shutdown` request was received. `exit` notifications make `MessageHandler::onNotify` return false, ending the loop.

`onInitialize` is the central setup path:

1. Chooses offset encoding from client capabilities unless forced by options.
2. Extracts workspace root and client feature capabilities.
3. Builds a directory-based compilation database if enabled, wraps it with an `OverlayCDB`, and configures command mangling/resource-dir/system include extraction.
4. Optionally creates `ModulesBuilder`.
5. Constructs `ClangdServer` under the captured background context and current offset encoding.
6. Builds the advertised `ServerCaps` object.
7. Binds the full LSP method set and feature-module LSP hooks.
8. Replies with server info and capabilities.
9. Applies initialization configuration, which may reparse open files or trigger background work.

Document synchronization is straightforward:

- `didOpen` calls `Server->addDocument` with full contents and `WantDiagnostics::Yes`.
- `didChange` fetches the current draft, applies incremental/full changes with `applyChange`, removes the document if changes cannot be applied, and then calls `addDocument` with the new contents.
- `didSave` reparses all open files if needed.
- `didClose` removes the document, drops diagnostic and semantic-token caches for it, and publishes empty diagnostics to clear the client.

Most feature handlers are thin adapters. They extract a file path and position/range from protocol params, call the corresponding `ClangdServer` method, and adapt results to client capabilities. Examples include completion item kind adjustment, signature-help label offset stripping, hierarchical-vs-flat document symbol results, code-action-vs-command fallback, and type hierarchy extension serialization.

Code actions flow through a more involved bridge:

1. Convert incoming LSP diagnostics to stored `DiagRef`s via `DiagRefMap`.
2. Populate `ClangdServer::CodeActionInputs`.
3. Convert returned quick fixes, rename actions, and tweak refs into LSP `CodeAction`s.
4. Fall back to commands when the client lacks structured code action support.
5. Mark a single quick fix as preferred where applicable.

Edits that require client application use `applyEdit`, which sends `workspace/applyEdit` and only replies to the original command once the client answers. Tweak and rename commands validate open-buffer compatibility before applying edits.

Diagnostics arrive asynchronously through the `ClangdServer::Callbacks` interface. `onDiagnosticsReady` converts clangd diagnostics to LSP diagnostics, optionally embeds code actions, updates `DiagRefMap`, and sends `textDocument/publishDiagnostics`.

Background index progress uses a small state machine. If the client supports progress, clangd creates a progress token unless the client supports implicit creation. Updates are buffered while creation is pending, reported while live, and ended when all queued work is complete.

## Dependencies

This implementation depends directly on the four requested local APIs plus many clangd subsystems:

- `ClangdServer` for core language features and callbacks.
- `Protocol` and `LSPBinder` for typed LSP params/results and JSON binding.
- `Transport` for JSON-RPC calls, notifications, replies, and the message loop.
- `GlobalCompilationDatabase`, `OverlayCDB`, `DirectoryBasedGlobalCompilationDatabase`, and `CommandMangler` for compile command setup.
- `ModulesBuilder` for experimental module support.
- `Diagnostics`, `SourceCode`, `SemanticHighlighting`, `TUScheduler`, `URI`, and `refactor/Tweak` for feature conversion and command execution.
- `support/Cancellation`, `support/Context`, `support/Trace`, `support/MemoryTree`, and `support/Threading` for cross-cutting runtime behavior.
- LLVM support libraries for JSON, errors, formatting, SHA, scoped cleanup, allocation, and raw streams.

## Integration Points

- Public entrypoint from the executable layer is `ClangdLSPServer::run()`, which consumes a `Transport`.
- All incoming LSP traffic enters through `MessageHandler`, then dispatches via `Handlers` populated by `LSPBinder`.
- The file owns `BaseCDB`, `CDB`, `ModulesManager`, and `Server` creation after `initialize`, so this is the integration boundary between process-level LSP state and the embeddable clangd engine.
- `ClangdServer::Callbacks` connect server background work back to LSP notifications: diagnostics, file status, background-index progress, inactive regions, and semantic refresh.
- Feature modules can extend LSP behavior through `Mod.initializeLSP(Binder, Params.rawCapabilities, ServerCaps)`.
- Outbound LSP client calls are centralized through `LSPBinder::OutgoingMethod` and `OutgoingNotification` members.

## Risks

- Request/reply lifecycle depends on every handler replying exactly once. `ReplyOnce` logs/asserts and may send an internal error if a call path drops the reply.
- The outstanding outbound client call table is bounded at 100 callbacks. A client that stops replying causes old callbacks to be failed and forgotten.
- `DiagRefMap` keys are range plus message, which the file comments call a temporary solution. Duplicate diagnostics with the same range/message can collide.
- `didChange` failures remove the draft to avoid serving incorrect results; after that, feature requests for the file will fail until the client reopens or resyncs.
- Semantic token delta correctness depends on per-file result IDs and cached tokens. If a client sends an old or unknown result ID, clangd falls back to full tokens.
- Several feature handlers capture `Server` references or drafts into asynchronous callbacks. The destructor sets `IsBeingDestroyed` and resets `Server` first to reduce lifetime hazards.
- Background progress has asynchronous create/reply state; failure to create progress disables future progress reporting to avoid repeated failed attempts.
- Formatting handlers dereference the current draft in callbacks; callers should only invoke them for tracked documents.
- `flattenSymbolHierarchy` has a suspicious parent-name expression (`ParentName ? "" : *ParentName`) that appears inverted, so flattened container names should be treated as a possible bug surface.

## Test/Build Signals

- The file exposes a clangd extension `sync` that blocks until background work is idle; this is explicitly intended for tests and returns an error if not idle after 60 seconds.
- `run()` clean-exit behavior is testable through a `shutdown` then `exit` sequence.
- Initialization behavior can be validated by checking advertised capabilities, command lists, selected offset encoding, and initialization-option effects on configuration/CDB.
- Document sync behavior should be tested with open/change/close, including malformed incremental changes and diagnostic clearing on close.
- Code action tests should cover both structured code actions and command fallback, diagnostic mapping, quick-fix preference, tweak command application, and rename conversion.
- Semantic tokens need full and delta tests with matching and mismatched `previousResultId`.
- Background indexing progress should be tested for unsupported, explicit create, implicit create, live updates, completion, and create failure.
- Build coverage requires the broader clangd target because this file depends on generated/protocol-heavy clangd libraries and LLVM support components.
