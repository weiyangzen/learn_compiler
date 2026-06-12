# Research: sources/llvm-project/clang-tools-extra/clangd/refactor/Tweak.h

## Purpose
Defines the base interface and execution model for clangd tweaks, which are small context-sensitive actions surfaced as code actions.

## Important APIs/data structures
- `class Tweak` with virtual `id`, `prepare`, `apply`, `title`, `kind`, and optional `hidden`.
- `Tweak::Selection` carries active document text, AST, cursor, selected range, selection tree, index, and apply-time filesystem.
- `Tweak::Effect` carries optional user message, file edits, and formatting preference.
- `REGISTER_TWEAK(Subclass)` registers a tweak and defines the ID.
- `prepareTweaks` and `prepareTweak` are discovery entry points.

## Control flow
Tweaks run in two stages. `prepare` is called frequently for many tweaks and must cheaply decide availability while storing state needed by `title` and `apply`. `apply` is called only after a successful prepare and produces edits or a message. Hidden tweaks are registered but off by default.

## Dependencies
Depends on clangd AST/selection/source/index/path types, Clang tooling replacements, LLVM errors and registry, and LSP code action kind strings through included protocol-related types.

## Integration points
Every listed tweak source implements this interface and uses `REGISTER_TWEAK`. Server code can filter by ID/kind/visibility, and feature modules can contribute tweak instances beyond the registry.

## Risks
The interface relies on stateful tweak objects: `title` and `apply` assume `prepare` has been called and returned true. Filesystem availability differs between prepare and apply, so cross-file tweaks must only use `Selection::FS` during application.

## Test/build signals
Build signal is successful registration and external template instantiation. Tests should enforce cheap prepare behavior, state preconditions, hidden tweak filtering, edit/message effects, and deterministic registration IDs.
