# Research: sources/llvm-project/lldb/unittests/DAP/ClientLauncherTest.cpp

## Purpose
This test validates DAP client-launcher parsing and VS Code URL escaping. It ensures user-facing client names are interpreted case-insensitively and that generated VS Code launcher URLs percent-encode unsafe bytes correctly.

## Important APIs/data structures
The file exercises `ClientLauncher::GetClientFrom`, the `ClientLauncher::Client` enum, `ClientLauncher::VSCode`, and `VSCodeLauncher::URLEncode`. Test inputs include ASCII safe characters, reserved URL characters, spaces, embedded NUL/control bytes via `llvm::StringRef`, and a UTF-8 `é`.

## Control flow
The first tests call `GetClientFrom` with lowercase, uppercase, mixed-case, invalid, and empty strings, then inspect the returned `std::optional`. `URLEncode` checks identity for RFC 3986 unreserved characters and percent encoding for all other tested bytes.

## Dependencies
The test depends on `ClientLauncher.h`, `llvm::StringRef`, `std::optional`, and gtest assertions.

## Integration points
Client launcher parsing feeds command-line or configuration options that choose a client-specific launch path. URL encoding feeds the VS Code launcher path where malformed escaping would break file paths, query strings, or binary payloads.

## Risks
The tests cover VS Code only and do not validate full launcher command construction, platform-specific shell escaping, or round-trip decoding. UTF-8 is tested only for one two-byte character.

## Test/build signals
Passing tests signal stable client-name parsing and byte-by-byte percent encoding. Failures suggest regressions in accepted launcher aliases or URL escaping rules that could make client handoff unreliable.
