# Research: sources/llvm-project/llvm/lib/Support/Regex.cpp

Source group: `group-006389-6ea5993a0c73`
Grouped report: `Docs/researches/groups/group-006389-6ea5993a0c73_research.md`

## `sources/llvm-project/llvm/lib/Support/Regex.cpp`
- Wraps LLVM’s POSIX-style regex engine (`llvm_regcomp`, `llvm_regexec`, `llvm_regfree`) behind `Regex`; constructors translate `IgnoreCase`, `Newline`, and `BasicRegex` into `REG_*` flags and compile with `REG_PEND`.
- Key APIs are `isValid`, `getNumMatches`, `match`, `sub`, `isLiteralERE`, and `escape`; `match` returns `StringRef` slices into the input, and `sub` performs a single-match replacement with `\g<ref>`, decimal backrefs, `\t`, and `\n`.
- Risks/study notes: abnormal `regexec` failures report `error` instead of local `rc`, so emitted diagnostics may be wrong; `sub` is not global replacement; `RegexMetachars` is the exact literal/escape policy used by `isLiteralERE` and `escape`.
