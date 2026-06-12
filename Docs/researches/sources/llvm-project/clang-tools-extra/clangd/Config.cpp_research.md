# Research: sources/llvm-project/clang-tools-extra/clangd/Config.cpp

## Purpose
This small implementation file provides the current-context access point for resolved clangd configuration.

## Important APIs and Data Structures
It defines the static `Config::Key` context key and implements `Config::current()`. `Config::current()` reads the active `Config` from `Context::current()` and falls back to a static default `Config` when no configuration has been bound.

## Control Flow
Higher-level code pushes a `Config` into clangd's context under `Config::Key`. Feature code calls `Config::current()` at use sites and either receives the bound config or default settings. There is no mutation or merging in this file.

## Dependencies
The implementation depends on `Config.h` and clangd `support/Context.h` through the `Config::Key` type and `Context::current()` accessor.

## Integration Points
Every feature that consults `Config::current()` depends on this context key. Config providers and schedulers are responsible for computing a resolved config and placing it in context before feature execution. Completion, diagnostics, include insertion, documentation formatting, and command mangling all consume the current config.

## Risks
Missing context binding silently yields defaults, which is convenient but can hide provider/scheduler bugs. The static default object is shared read-only in practice; any accidental mutation through a non-const path would affect all defaulted calls, though `current()` returns const.

## Test and Build Signals
Tests should verify default fallback and context-bound lookup. Build failures here are unlikely except for context API changes.
