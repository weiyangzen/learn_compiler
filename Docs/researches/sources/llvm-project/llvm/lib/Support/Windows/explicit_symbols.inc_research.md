# Research: sources/llvm-project/llvm/lib/Support/Windows/explicit_symbols.inc

Source group: `group-006393-bcf7dc2a69c6`
Grouped report: `Docs/researches/groups/group-006393-bcf7dc2a69c6_research.md`

## `sources/llvm-project/llvm/lib/Support/Windows/explicit_symbols.inc`
- Purpose: macro-driven list of runtime symbols LLVM may need to reference explicitly on Windows toolchains.
- Important symbols/configuration: `EXPLICIT_SYMBOL` / `EXPLICIT_SYMBOL2` entries for stack probes (`__chkstk*`), `alloca`, `__main`, libgcc 64-bit helper routines (`__divdi3`, `__umoddi3`, etc.), and MSVC float shims on x86 via `INLINE_DEF_FLOAT_SYMBOL`.
- Dependencies: compile-time feature macros such as `HAVE___DIVDI3`, `_MSC_VER`, `_M_IX86`; consuming file must define the expansion macros.
- Integration role: centralizes ABI/runtime symbol declarations used by support code or JIT/binary-tooling paths that need explicit references rather than ordinary linking.
- Risks: correctness depends entirely on build-system feature detection macros; symbol names are ABI- and toolchain-sensitive; one comment notes `__main` should ideally not be called.
- Study notes: this is effectively data, not logic; useful when tracking Windows/libgcc/msvcrt compatibility issues.
