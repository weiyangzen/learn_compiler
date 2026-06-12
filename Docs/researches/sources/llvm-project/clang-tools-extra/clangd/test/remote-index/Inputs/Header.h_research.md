# Research: sources/llvm-project/clang-tools-extra/clangd/test/remote-index/Inputs/Header.h

## Purpose

Provides a header fixture for remote-index tests.

## Important APIs and Data Structures

Declares namespace `clang::clangd::remote`, function `getFoo(bool Argument)`, and namespace scaffolding used by symbol lookup tests.

## Control Flow

Remote-index tests index this header and query the resulting remote index for declarations and references.

## Dependencies

Depends only on C++ namespace/function declaration syntax.

## Integration Points

Integrated with `Source.cpp` and remote-index pipeline helpers.

## Risks

Changing namespaces or symbol names changes remote-index lookup expectations.

## Test and Build Signals

Signals are remote-index tests resolving `getFoo` and associated namespace symbols.
