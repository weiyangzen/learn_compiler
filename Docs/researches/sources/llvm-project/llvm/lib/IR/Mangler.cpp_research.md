# Research: sources/llvm-project/llvm/lib/IR/Mangler.cpp

Source group: `group-006351-1889786be23d`
Grouped report: `Docs/researches/groups/group-006351-1889786be23d_research.md`

## `sources/llvm-project/llvm/lib/IR/Mangler.cpp`
- Purpose: target-aware symbol mangling helper for IR globals/functions and COFF linker-directive emission.
- Important symbols: `getNameWithPrefixImpl()` applies DataLayout-driven prefixes and honors the `\1` “do not mangle” escape; `Mangler::getNameWithPrefix()` handles private/linker-private cases, anonymous globals, and Microsoft calling convention special cases; `addByteCountSuffix()` computes stdcall/fastcall/vectorcall suffixes; COFF helpers emit `/EXPORT`, `/INCLUDE`, and exclude-symbol directives; `getArm64ECMangledFunctionName()` / `getArm64ECDemangledFunctionName()` handle ARM64EC name translation.
- Dependencies/configuration: driven by `DataLayout`, `CallingConv`, `Triple`, `GlobalValue`/`Function`, and demangler helpers for ARM64EC insertion points.
- Integration role: shared low-level utility for asm/object emission and linker option generation, especially on COFF/Windows targets.
- Risks: behavior is highly target- and calling-convention-specific; byte-count suffix calculation depends on ABI-relevant attributes like `sret`, `byval`, and `inalloca`; directive quoting only permits a restricted safe character set.
- Study notes: separate the generic prefixing path from the Microsoft ABI special cases; COFF export/include helpers build on the same mangling core.
