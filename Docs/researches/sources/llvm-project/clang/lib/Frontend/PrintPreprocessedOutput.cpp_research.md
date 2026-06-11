# Research: sources/llvm-project/clang/lib/Frontend/PrintPreprocessedOutput.cpp

Source group: `group-004918-24852780c5bf`
Grouped report: `Docs/researches/groups/group-004918-24852780c5bf_research.md`

## `sources/llvm-project/clang/lib/Frontend/PrintPreprocessedOutput.cpp`
Purpose: implement `-E`-style preprocessor output, including macro dumps, line markers, preserved directives/pragmas, module import rewriting, and `#embed` handling.

Important symbols: `PrintMacroDefinition()` reconstructs a valid `#define`; `PrintPPOutputPPCallbacks` is the main stateful printer, tracking current line/file, emitted-token/directive state, whitespace minimization, line marker mode, directive-only mode, system-include suppression, token concatenation hazards, and skipped annotation-token counts; `UnknownPragmaHandler` reprints unknown pragmas with optional token expansion; `PrintPreprocessedTokens()` consumes tokens and emits spelling while specially handling annotation tokens such as module begin/end, header units, embed payloads, and preprocessed module/import directives; `DoPrintMacros()` implements `-dM`; `DoPrintPreprocessedInput()` wires everything together.

Dependencies: uses `Preprocessor`, `PPCallbacks`, `PragmaHandler`, `TokenConcatenation`, `PreprocessorOutputOptions`, source locations via `SourceManager`, and many token kinds (`annot_module_*`, `annot_embed`, `kw_import`, `kw_module`, etc.).

Integration role: this is the frontend’s textual-output backend for preprocessing. Callback methods re-emit structural events (`#include`, `#pragma`, `#ident`, diagnostics pragmas, `#embed`) while token streaming handles ordinary lexed content. Options such as `ShowLineMarkers`, `ShowMacros`, `DirectivesOnly`, `KeepSystemIncludes`, and `MinimizeWhitespace` materially change behavior.

Risks: output fidelity depends on delicate whitespace and line-tracking logic (`MoveToLine`, `HandleWhitespaceBeforeTok`, `HandleNewlinesInToken`); annotation-token skipping for `#embed` is explicitly described as a kludge; module begin/end token timing is noted as mismatched with file callbacks; concatenation avoidance is heuristic and easy to regress when new token kinds are added.

Study notes: read `DoPrintPreprocessedInput()` first for setup, then `PrintPPOutputPPCallbacks::FileChanged`, `InclusionDirective`, and `PrintPreprocessedTokens()` for the core printing semantics. This file is a good map of how Clang represents nontrivial preprocessor events in token/callback form.
