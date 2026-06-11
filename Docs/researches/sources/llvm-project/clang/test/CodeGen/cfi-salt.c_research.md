# Research: sources/llvm-project/clang/test/CodeGen/cfi-salt.c

Source group: `group-005763-cf200b8f8668`
Grouped report: `Docs/researches/groups/group-005763-cf200b8f8668_research.md`

## `sources/llvm-project/clang/test/CodeGen/cfi-salt.c`
- Purpose: tests KCFI type hashing with and without `cfi_salt`, including GNU and C++11 attribute spellings.
- Important symbols/configuration: `__cfi_salt("pepper")`, empty salt, address-taken vs non-address-taken declarations, typed function pointers, struct member pointers, and optional `-fpatchable-function-entry-offset=3`.
- Dependencies/integration: checks `!kcfi_type` metadata on definitions/declarations, `"kcfi"` operand bundle hashes on indirect calls, emitted module asm for `__kcfi_typeid_*`, and module flags `!"kcfi"` / `!"kcfi-offset"`.
- Risks/study notes: the empty-salt case intentionally aliases unsalted hashes; address-taken status controls whether declarations get exported `__kcfi_typeid` symbols.
