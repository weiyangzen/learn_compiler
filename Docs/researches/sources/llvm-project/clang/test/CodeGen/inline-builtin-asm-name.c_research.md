# Research: sources/llvm-project/clang/test/CodeGen/inline-builtin-asm-name.c

Source group: `group-005768-7765d6e6a3cd`
Grouped report: `Docs/researches/groups/group-005768-7765d6e6a3cd_research.md`

## `sources/llvm-project/clang/test/CodeGen/inline-builtin-asm-name.c`
Purpose: regression for inline builtin wrappers that also carry an `__asm__` alternate symbol name. The important symbols are `vsnprintf` declared as `__asm__("_asm_func_name")`, the generated internal helper `"_asm_func_name.inline"`, and the call through `__mingw_vsnprintf`. Dependencies are MinGW/i686 Windows naming conventions and disabled LLVM opts to keep helper structure visible. Integration role: checks Clang’s inline-builtin emission does not lose asm renaming or collide with real declarations. Risk: symbol naming is ABI-facing and Windows leading-underscore decoration matters.
