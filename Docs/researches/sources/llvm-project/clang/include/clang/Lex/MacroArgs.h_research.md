# Research: sources/llvm-project/clang/include/clang/Lex/MacroArgs.h

Source group: `group-004804-f865b18f7c10`
Grouped report: `Docs/researches/groups/group-004804-f865b18f7c10_research.md`

## `sources/llvm-project/clang/include/clang/Lex/MacroArgs.h`
- Purpose: runtime container for one function-like macro invocation’s actual arguments, both unexpanded and lazily pre-expanded.
- Key representation: final class using `llvm::TrailingObjects<MacroArgs, Token>`; stores concatenated raw argument tokens with `eof` separators, `VarargsElided`, cached pre-expanded token vectors, freelist link `ArgCache`, and expected argument count.
- Core API: `create`, `destroy`, `ArgNeedsPreexpansion`, `getUnexpArgument`, `getArgLength`, `getPreExpArgument`, `invokedWithVariadicArgument`, and `StringifyArgument`.
- Dependencies/integration: closely tied to `MacroInfo`, `Preprocessor`, and token stream expansion behavior in macro substitution.
- Risks/study notes: token storage layout is compact but manual; callers rely on sentinel EOF tokens and PP-managed allocation/recycling, so lifetime bugs or separator miscounts would corrupt expansions.
