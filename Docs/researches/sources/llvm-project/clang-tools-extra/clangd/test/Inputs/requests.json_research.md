# Research: sources/llvm-project/clang-tools-extra/clangd/test/Inputs/requests.json

## Purpose

Provides a small JSON-RPC request fixture for clangd tests.

## Important APIs and Data Structures

The important data is the sequence of JSON request objects consumed by test drivers.

## Control Flow

Tests feed the JSON into clangd or helper tools and compare responses or side effects.

## Dependencies

Depends on LSP/JSON-RPC message shape and any file paths embedded in the fixture.

## Integration Points

Integrated with clangd protocol tests that replay canned requests.

## Risks

Malformed JSON or stale method/parameter names cause tests to fail before exercising server behavior.

## Test and Build Signals

Signals are lit or unit tests that successfully parse and replay the request fixture.
