# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsX86Base.td

Source group: `group-004787-1c488073c011`
Grouped report: `Docs/researches/groups/group-004787-1c488073c011_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsX86Base.td`
Defines reusable TableGen classes for x86 builtin declarations. `X86Prefix` centralizes the `__builtin_ia32_` prefix, `X86Builtin` adds that prefix plus `EnableOpenCLLong`, while `X86NoPrefixBuiltin` and `X86LibBuiltin` model unprefixed target builtins and library-backed builtins. It depends on `BuiltinsBase.td`’s `TargetBuiltin`, `TargetLibBuiltin`, and naming/prototype machinery, and is the base layer consumed by x86/x86_64 builtin databases. Main risk is metadata drift: changing prefixing or default properties here silently changes many generated builtin spellings and availability rules.
