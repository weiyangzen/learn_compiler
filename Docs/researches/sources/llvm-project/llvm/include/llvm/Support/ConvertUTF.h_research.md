# Research: sources/llvm-project/llvm/include/llvm/Support/ConvertUTF.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/ConvertUTF.h`
- Purpose: imported Unicode conversion interface plus LLVM-specific wrappers for UTF-8/16/32 and Windows codepage bridges.
- Important symbols: fundamental types (`UTF8`, `UTF16`, `UTF32`), `ConversionResult`, `ConversionFlags`, low-level `Convert*` routines, validators (`isLegalUTF8Sequence`, `isLegalUTF8String`), helpers like `convertUTF8Sequence`, `ConvertUTF8toWide`, `convertUTF16ToUTF8String`, `convertUTF32ToUTF8String`, `convertUTF8ToUTF16String`.
- Configuration: strict vs lenient conversion is explicit; the header documents malformed-sequence behavior in detail.
- Dependencies: `Compiler.h`, standard strings, optional `<system_error>` on Windows, plus forward-declared LLVM container/string types.
- Integration role: canonical encoding conversion layer used by parsers, filesystem/path utilities, diagnostics, and Windows interop.
- Risks: pointer-based APIs require callers to manage bounds and updated cursor pointers correctly; partial vs full UTF-8-to-UTF-32 functions differ only in incomplete-sequence handling, which is easy to misuse.
- Study notes: the comments are part of the contract here; for review work, separate the legacy low-level Unicode API from the higher-level LLVM wrappers, which are the likely call sites in modern code.
