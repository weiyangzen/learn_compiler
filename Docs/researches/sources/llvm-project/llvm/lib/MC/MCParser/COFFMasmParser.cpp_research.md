# Research: sources/llvm-project/llvm/lib/MC/MCParser/COFFMasmParser.cpp

Source group: `group-006359-aa2ad153e662`
Grouped report: `Docs/researches/groups/group-006359-aa2ad153e662_research.md`

## `sources/llvm-project/llvm/lib/MC/MCParser/COFFMasmParser.cpp`

MASM-flavored COFF parser extension. It handles MASM-only directives and relaxed syntax on top of COFF output, especially procedures, segments, includelib/alias, and a minimal x64 unwind subset.

Important symbols and configuration:
- `Initialize()` registers MASM directives such as `.allocstack`, `.endprolog`, `alias`, `includelib`, `option`, `proc`, `endp`, `segment`, `ends`, simplified segment directives (`.code`, `.data`, `.data?`), and many ignored listing/processor directives.
- `parseDirectiveSegment()` maps MASM `SEGMENT` syntax into COFF sections, parsing alignment keywords (`byte/word/dword/para/page/align(n)`), aliasing, `readonly`, and section characteristics.
- `parseDirectiveProc()` defines a procedure symbol, marks it external/function-typed via `MCSymbolCOFF`, optionally starts WinCFI if `frame` is present, and emits the label.
- `CurrentProcedures` and `CurrentProceduresFramed` track nesting/matching for `proc`/`endp`.
- `parseDirectiveIncludelib()` emits `/DEFAULTLIB:<lib>` into `.drectve`, which is COFF/Windows-specific linker control.
- `parseDirectiveAlias()` parses angle-bracketed names and emits a weak reference alias.

Dependencies and integration:
- Also built as an `MCAsmParserExtension`, relying on generic parser services plus COFF streamer/section APIs.
- Uses `MCTargetAsmParser` only indirectly; most semantics here are format/dialect-specific and routed straight to `MCStreamer`.
- Shares COFF section creation with `MCContext::getCOFFSection` and uses `SectionKind` to derive defaults from segment class.

Risks and edge cases:
- Many MASM features are explicitly ignored or unsupported; accepted source may silently skip directives (`IgnoreDirective`) or fail on options like non-`none` prologue/epilogue macros.
- `parseDirectiveProc()` only partially models MASM procedure attributes; `far` is rejected, `near` is mostly ignored, and parameter/prototype semantics are absent.
- `SEGMENT` parsing keeps consuming tokens until EOL with loose structure; unexpected token kinds that do not match handled branches can fall through awkwardly.
- Procedure tracking is stack-based; mismatched `endp` names are diagnosed, but nested/abnormal control flow depends on correct source ordering.

Study notes:
- This file is best read as a compatibility shim, not a full MASM implementation.
- Focus on `segment`, `proc/endp`, and `includelib`; those are the key ABI/build-affecting behaviors visible here.
- Compare against `COFFAsmParser.cpp` to separate generic COFF semantics from MASM syntax adaptation.
