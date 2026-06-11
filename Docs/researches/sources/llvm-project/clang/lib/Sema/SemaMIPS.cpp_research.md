# Research: sources/llvm-project/clang/lib/Sema/SemaMIPS.cpp

Source group: `group-004975-f595e0e5772e`
Grouped report: `Docs/researches/groups/group-004975-f595e0e5772e_research.md`

## `sources/llvm-project/clang/lib/Sema/SemaMIPS.cpp`
- Purpose: MIPS-specific semantic checks in Clang Sema for builtin calls and the MIPS `interrupt` attribute.
- Important symbols: `CheckMipsBuiltinFunctionCall` is the entry point; `CheckMipsBuiltinCpu` gates builtin ID ranges on target features (`dsp`, `dspr2`, `msa`); `CheckMipsBuiltinArgument` hardcodes immediate-argument range/multiple validation with `BuiltinConstantArgRange` and `BuiltinConstantArgMultiple`; `handleInterruptAttr` validates function shape and builds `MipsInterruptAttr`.
- Dependencies/configuration: relies on `TargetInfo::hasFeature`, target builtin enums from `TargetBuiltins.h`, shared attribute helpers from `Attr.h` / `ParsedAttr.h`, and standard Sema diagnostics.
- Integration role: this is a target hook layer sitting between parsed calls/attributes and target-independent Sema, rejecting illegal builtin usage before IR/codegen and attaching target ABI-relevant attributes to declarations.
- Risks/study notes: builtin validation is range-switch driven and explicitly marked with `FIXME` for TableGen generation and stricter signedness, so enum drift or new builtins can silently desynchronize checks; the `interrupt` path also manually enforces `mips16` exclusion because spelling is shared across targets.
