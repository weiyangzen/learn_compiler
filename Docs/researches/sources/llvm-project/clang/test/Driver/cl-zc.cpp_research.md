# Research: sources/llvm-project/clang/test/Driver/cl-zc.cpp

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/cl-zc.cpp`
- Purpose: tests `/Zc:*` conformance switches and `/kernel` restrictions.
- Key coverage: trigraphs, sized deallocation, aligned new, strict strings, `wchar_t`, thread-safe statics, TLS guards, dllexport inlines, delayed template parsing via `/Zc:twoPhase`, `char8_t`, and `/kernel` conflicts with RTTI/exceptions/`/arch`.
- Dependencies/integration: `%clang_cl -###`.
- Risks/study notes: mixes active flags, ignored flags, and warning-on-disable behavior, so it is partly a compatibility-policy file.
