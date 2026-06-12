# Research: sources/llvm-project/clang-tools-extra/clangd/ClangdLSPServer.h

## Purpose

`ClangdLSPServer.h` declares the LSP-facing server class that exposes `ClangdServer` features over Language Server Protocol JSON-RPC. It defines the process-facing API (`run`, `profile`), construction options, callback hooks from `ClangdServer`, all implemented LSP handlers, outbound LSP methods/notifications, and the LSP-specific state needed to adapt client capabilities and maintain per-session caches.

## Important APIs/Data Structures

- `ClangdLSPServer`: private implementation of `ClangdServer::Callbacks` and `LSPBinder::RawOutgoing`.
- `ClangdLSPServer::Options`: extends `ClangdServer::Options` with LSP/session options:
  - `ConfigProvider`
  - `UseDirBasedCDB`
  - `Encoding`
  - `MemoryCleanup`
  - LSP-global feature settings such as completion, signature help markup, rename options, tweak filtering, reference limit, and experimental modules.
- Public methods:
  - Constructor taking `Transport`, `ThreadsafeFS`, and options.
  - Destructor that blocks on outstanding background tasks through owned components.
  - `run()`, which runs the LSP loop.
  - `profile(MemoryTree&)`, which reports memory usage.
- Callback overrides:
  - `onDiagnosticsReady`
  - `onFileUpdated`
  - `onBackgroundIndexProgress`
  - `onSemanticsMaybeChanged`
  - `onInactiveRegionsReady`
- LSP method/notification handlers: declarations cover initialization, shutdown, sync, document lifecycle, formatting, symbols, folding, code actions, completion, navigation, references, hover, type/call hierarchy, inlay hints, config changes, semantic tokens, memory usage, AST dumping, and commands.
- Outbound methods/notifications:
  - `ApplyWorkspaceEdit`
  - `ShowMessage`
  - `PublishDiagnostics`
  - `NotifyFileStatus`
  - `PublishInactiveRegions`
  - Work-done progress create/begin/report/end
  - `SemanticTokensRefresh`
- Per-session caches and capability flags:
  - `DiagRefMap`
  - `LastSemanticTokens`
  - supported symbol/completion kinds
  - structured code-action support
  - document-change/change-annotation support
  - file-status support
  - hover markup format
  - signature-help label-offset support
  - background-index progress state.

## Control Flow

The header makes clear that `ClangdLSPServer` is initialized lazily. The object can be constructed before the LSP `initialize` request, but `BaseCDB`, `CDB`, `Server`, and `ModulesManager` are created by the initialize handler. Until then, only the `initialize` handler is expected to be bound.

Once initialized, incoming protocol messages are routed by a nested `MessageHandler` through `LSPBinder::RawHandlers`. The declared handler signatures distinguish notifications from calls: notifications return `void`, while calls take a `Callback<Response>` that must eventually be invoked.

The object receives asynchronous events from `ClangdServer` through the private callback overrides. These callbacks turn core-server events into LSP notifications or requests.

Outbound communication bypasses direct `Transport` access in most code. The header centralizes it behind `LSPBinder` outgoing members and the private `callMethod`/`notify` implementations. A `TranspWriter` mutex serializes writes.

## Dependencies

The declaration depends on:

- `ClangdServer.h` for the embedded core server and inherited options.
- `Diagnostics.h` for diagnostic conversion and diagnostic options.
- `GlobalCompilationDatabase.h` for compilation database ownership.
- `LSPBinder.h`, `Protocol.h`, and `Transport.h` for LSP types and message binding.
- `support/Context.h`, `support/MemoryTree.h`, `support/Path.h`, and `support/Threading.h` for runtime context, profiling, paths, and throttling.
- LLVM ADT/JSON support.
- Standard library concurrency and ownership types including `mutex`, `atomic`, `optional`, `unique_ptr`, and `vector`.

Several declared members refer to types not defined in this header, such as `OverlayCDB`, `ModulesBuilder`, `BackgroundQueue::Stats`, `Tweak`, `ConfigurationSettings`, and many protocol params/results, making this a coordination point across clangd subsystems.

## Integration Points

- `Transport` is the process/IO boundary for LSP traffic.
- `ThreadsafeFS` is passed through to the directory CDB and `ClangdServer`.
- `GlobalCompilationDatabase` and `OverlayCDB` connect LSP initialization/configuration to compile command discovery and overrides.
- `ClangdServer` is the feature engine; almost every LSP handler delegates to it.
- `LSPBinder` is used in two directions: binding incoming protocol methods and emitting outgoing methods/notifications.
- `ConfigProvider` can override `ClangdServer::ContextProvider`, making LSP initialization a configuration bootstrap point.
- `FeatureModules` from inherited `ClangdServer::Options` can add extra LSP methods and capabilities during initialization.

## Risks

- The class has many capability flags that must stay synchronized with `onInitialize` negotiation and handler behavior. Missing a flag update can produce protocol-incompatible responses.
- `Server` is optional and only exists after initialization; handlers must not assume it is populated before `initialize`.
- Multiple mutex-protected maps (`DiagRefMap`, `LastSemanticTokens`) are accessed from asynchronous callbacks and request handlers, so future edits must maintain locking discipline.
- `RawOutgoing` exposes low-level call/notify functionality, but comments warn most code should use `LSPBinder`; direct use risks inconsistent serialization, logging, or synchronization.
- The diagnostic mapping uses a temporary range/message key and may be ambiguous for repeated diagnostics.
- Background progress state is protected by a dedicated mutex and has a state-machine invariant; additional progress behavior must preserve its transitions.
- `ShutdownRequestReceived` and `IsBeingDestroyed` encode lifecycle assumptions used by message handling and reply cleanup.

## Test/Build Signals

- The header declares the shape of unit/integration tests: construct with a fake `Transport`, send `initialize`, then exercise bound methods and callbacks.
- `run()` clean-exit semantics require testing both normal shutdown/exit and transport-error exits.
- Capability negotiation tests should verify that flags such as code action structure, hierarchical symbols, document changes, semantic-token refresh, and progress support affect responses and registered outgoing methods.
- Concurrency-sensitive tests should stress diagnostics, semantic-token deltas, background progress, and destruction while work is pending.
- Build signals come from consumers that instantiate `ClangdLSPServer`; because the header inherits from `ClangdServer::Options`, option changes in `ClangdServer.h` can affect ABI/API and initialization behavior here.
