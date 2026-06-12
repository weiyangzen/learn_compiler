# Research: sources/llvm-project/lldb/tools/lldb-dap/ClientLauncher.h

## Purpose

`ClientLauncher.h` declares lldb-dap client launcher abstractions for VS Code startup and URL printing.

## Important APIs and Data Structures

- `ClientLauncher::Client` enum contains `VSCode` and `VSCodeURL`.
- Abstract `Launch` returns `llvm::Error`.
- Static factories parse client names and create launcher instances.
- `VSCodeLauncher` adds `GetLaunchURL` and `URLEncode`; `VSCodeURLPrinter` overrides `Launch`.

## Control Flow

Consumers select a client type, create a polymorphic launcher, and call `Launch` with command-line argument strings to either open or print the VS Code launch URL.

## Dependencies

Depends on LLVM `StringRef`, `Error`, and STL vector/memory/optional types through declarations used in the header.

## Integration Points

Provides the interface implemented by `ClientLauncher.cpp` and consumed by lldb-dap command-line launcher code.

## Risks

The API assumes the argument vector has the shape expected by VS Code URL generation but does not encode that contract in the type system. Header includes must provide `std::optional`, `std::unique_ptr`, and `std::string` transitively or directly in consumers.

## Test and Build Signals

Build signals are successful inclusion by launcher users. Runtime signals are correct factory behavior and propagated `llvm::Error` results.
