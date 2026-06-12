# Research: sources/llvm-project/clang-tools-extra/clangd/CodeComplete.h

## Purpose
This header declares clangd's code completion and signature-help API. It defines the configuration knobs consumed by the implementation, the semi-structured completion result model used for testing and LSP conversion, parser/index speculative state, and helper functions for determining completion prefixes and implicit-trigger eligibility.

## Important APIs and Data Structures
`CodeCompleteOptions` controls snippets, ineligible results, preamble loading, overload bundling, limits, documentation format, insert/replace ranges, include insertion/import policy, origin display, index access, fix-its, all-scopes completion, argument-list style, code-pattern filtering, macro filtering, ranking model, result-recording hooks, and decision-forest scoring. `CodeCompletion` stores name/filter/scope/qualifier/signature/snippet/return type/docs/kind/origin/includes/fix-its/ranges/scores/deprecation and renders itself to `CompletionItem`. `CodeCompleteResult` wraps completions with context, has-more flag, insert/replace ranges, and whether a real parser ran. `SpeculativeFuzzyFind` carries cached, actual, and async index fuzzy-find state. `CompletionPrefix` is the heuristic unqualified name plus qualifier immediately before the cursor.

## Control Flow
Consumers construct `CodeCompleteOptions`, optionally attach an index and signal providers, and call `codeComplete()` with a file, position, preamble, and parse inputs. The implementation returns `CodeCompleteResult`; clients render individual `CodeCompletion` values to LSP items when needed. Signature help uses the parallel `signatureHelp()` entry point and returns protocol `SignatureHelp`. Helper APIs are used by indexing (`isIndexedForCodeCompletion()`), speculative/fallback completion (`guessCompletionPrefix()`), and editor trigger handling (`allowImplicitCompletion()`).

## Dependencies
The header depends on clangd `ASTSignals`, `Compiler`, `Config`, `Protocol`, `Quality`, path and markup support, index symbols, clang Sema code-completion types, and LLVM containers. It forward-declares `PreambleData` and clang declarations to avoid exposing implementation-heavy dependencies where possible.

## Integration Points
Higher layers such as clangd server/TU scheduling code use this as the public boundary for completion. The index pipeline uses `isIndexedForCodeCompletion()` to decide which declarations can participate in code completion. Configuration compiled from `Config.h` maps directly into `CodeCompleteOptions` fields like `AllScopes`, `ArgumentLists`, `HeaderInsertion`, `CodePatterns`, and `MacroFilter`. LSP conversion happens through `CodeCompletion::render()`.

## Risks
The header is a cross-layer contract: changing fields can affect config mapping, LSP rendering, tests, and ranking instrumentation. `RecordCCResult` and `DecisionForestScorer` expose internal scoring data and must remain valid for experiments. `Index`, `MainFileSignals`, and parse inputs are raw pointers/references managed by callers, so lifetime assumptions matter. Insert/replace range semantics must stay aligned with LSP client capabilities.

## Test and Build Signals
Compilation catches most API drift with clang Sema or clangd protocol types. Behavioral tests should verify option translation to clang `CodeCompleteOptions`, rendering fields, score fields for client-side filtering, insert/replace support, speculative request cache behavior, and declaration eligibility for code-completion indexing.
