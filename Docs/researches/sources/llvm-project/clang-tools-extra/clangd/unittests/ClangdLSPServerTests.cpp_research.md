# Research: sources/llvm-project/clang-tools-extra/clangd/unittests/ClangdLSPServerTests.cpp

## Purpose
`ClangdLSPServerTests.cpp` tests clangd's LSP server layer, including request/notification handling, diagnostics publication, latency metrics, clang-tidy fixes, feature modules, config integration, completion robustness, call hierarchy routing, and shutdown races.

## Important APIs/Data Structures
The central fixture `LSPTest` owns `MockFS`, `ClangdLSPServer::Options`, `FeatureModuleSet`, an `LSPClient`, a logging session, a `ClangdLSPServer`, and a server thread. It uses `start()` to initialize the server over the test transport and `stop()` to send shutdown/exit. The file defines `diagMessage` and a `capture()` callback helper, and tests `FeatureModule`, `LSPBinder`, `OutgoingNotification`, `Callback`, `ASTListener`, and client JSON calls.

## Control Flow
Tests start a server, open/change/save/close files through `LSPClient`, call LSP methods, and compare JSON responses or captured notifications. Some tests configure clang-tidy providers or config providers before startup. Feature-module tests register custom LSP notifications/methods or AST diagnostic hooks, then verify scheduler and shutdown behavior. Regression tests send out-of-range completion positions or stop the server during rename to verify responses rather than crashes.

## Dependencies
The file depends on clangd LSP/server/config/diagnostic/feature-module infrastructure, test filesystem/client/tracer/threading helpers, Clang diagnostics, LLVM JSON and error utilities, gMock/gTest, and standard synchronization/thread primitives. clang-tidy-related tests require `CLANGD_TIDY_CHECKS`.

## Integration Points
These are integration tests for the boundary between LSP JSON protocol and `ClangdServer`. They validate routing for definition, diagnostics, code actions, executeCommand, call hierarchy, config-driven CDB selection, custom feature modules, AST listeners, and server shutdown.

## Risks
Tests are sensitive to asynchronous diagnostics and server-thread shutdown ordering. clang-tidy checks are conditionally skipped when not linked, so coverage depends on build configuration. JSON response shapes and diagnostic wording are part of expectations and can drift with protocol or diagnostic changes.

## Test/Build Signals
The file is included in `ClangdTests`. Passing signals are `LSPTest.*` gTests completing without deadlock, expected JSON values for requests/notifications, recorded latency metrics, stable diagnostics after file saves/changes, and no crashes in the documented regression cases.
