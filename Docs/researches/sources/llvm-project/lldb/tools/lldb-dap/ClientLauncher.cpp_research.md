# Research: sources/llvm-project/lldb/tools/lldb-dap/ClientLauncher.cpp

## Purpose

`ClientLauncher.cpp` implements helper launchers that start or print a VS Code URL for connecting to lldb-dap.

## Important APIs and Data Structures

- `ClientLauncher::GetClientFrom` maps strings `vscode` and `vscode-url` to enum values.
- `ClientLauncher::GetLauncher` creates `VSCodeLauncher` or `VSCodeURLPrinter`.
- `VSCodeLauncher::URLEncode` percent-encodes URL arguments.
- `GetLaunchURL` builds the `vscode://llvm-vs-code-extensions.lldb-dap/start?...` URL.
- `VSCodeLauncher::Launch` runs `code --open-url`; `VSCodeURLPrinter::Launch` prints the URL.

## Control Flow

Callers parse a requested client name, obtain a launcher instance, pass launch arguments, and either invoke the VS Code command-line tool or print the generated URL. URL construction encodes each argument and joins them as repeated `args=` query components after the `program` parameter.

## Dependencies

Depends on LLVM `StringRef`, `StringSwitch`, `StringExtras`, `formatv`, `raw_string_ostream`, `outs`, C `std::system`, and the launcher declarations.

## Integration Points

Used by lldb-dap tooling paths that can bootstrap a VS Code debugging session from command-line arguments.

## Risks

`std::system` command construction is risky if the URL contains shell-sensitive characters; encoding reduces but does not fully model shell quoting. `URLEncode` passes `char` to `isalnum`, which can be undefined for negative signed chars. `GetLaunchURL` asserts nonempty args but does not handle empty input in release builds before indexing semantics in the URL contract.

## Test and Build Signals

Build signals are successful lldbDAP compilation with LLVM support. Runtime signals include correct mapping of client names, valid VS Code URLs, printed URL mode, and successful `code --open-url` invocation where VS Code is installed.
