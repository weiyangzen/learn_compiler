# Research: sources/llvm-project/clang-tools-extra/clang-include-fixer/tool/clang-include-fixer.el

## Purpose
This Emacs Lisp file provides asynchronous Emacs integration for running `clang-include-fixer`, choosing a header, and applying the edited buffer.

## Important APIs and Data Structures
User commands include `clang-include-fixer`, `clang-include-fixer-at-point`, and `clang-include-fixer-from-symbol`. Custom variables configure executable, DB format, and init string. Internal helpers manage processes, JSON parsing/encoding, symbol detection, overlays, and buffer replacement.

## Control Flow
Commands start `clang-include-fixer` with `-stdin` and either `-output-headers` or `-query-symbol`. The sentinel parses JSON, prompts if multiple headers are available, highlights symbol ranges, then starts a second process with `-insert-header=<json>`. The final callback replaces the buffer if it has not changed since selection.

## Dependencies
It depends on `cl-lib`, `json`, `let-alist`, Emacs process APIs, and the external `clang-include-fixer` executable.

## Integration Points
The file consumes the JSON contract emitted by `ClangIncludeFixer.cpp` and sends the chosen context back through `-insert-header`. It exposes `clang-include-fixer-add-include-hook` for downstream editor customizations.

## Risks
Asynchronous replacement can race with user edits, handled by a modification tick check. Remote file support is conditional. Offset conversion depends on Emacs version aliases for older releases.

## Test/Build Signals
ERT tests cover key helpers. Integration testing should run against a real executable with a temporary C++ buffer, multiple candidates, and non-ASCII content.
