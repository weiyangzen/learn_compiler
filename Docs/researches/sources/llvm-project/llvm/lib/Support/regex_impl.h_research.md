# Research: sources/llvm-project/llvm/lib/Support/regex_impl.h

Source group: `group-006394-1ade942e6c30`
Grouped report: `Docs/researches/groups/group-006394-1ade942e6c30_research.md`

## `sources/llvm-project/llvm/lib/Support/regex_impl.h`
- Purpose: internal/public-facing API header for LLVM’s bundled regex implementation.
- Important symbols/config: defines `llvm_regoff_t`, `llvm_regmatch_t`, `llvm_regex_t`, compile flags (`REG_EXTENDED`, `REG_ICASE`, `REG_NEWLINE`, `REG_PEND`, etc.), exec flags (`REG_STARTEND`, `REG_BACKR`, `REG_LARGE`), and error codes.
- Dependencies/integration: `llvm_regex_t.re_g` points at `struct re_guts` from `regex2.h`; all core entry points (`llvm_regcomp`, `llvm_regexec`, `llvm_regfree`, `llvm_regerror`, `llvm_strlcpy`) are declared here with `extern "C"` guards.
- Risks/study notes: `re_magic`/`re_g->magic` are ABI-level validity sentinels; `REG_PEND` relies on caller-populated `re_endp`; `REG_BACKR` and `REG_LARGE` expose engine-selection behavior to callers.
