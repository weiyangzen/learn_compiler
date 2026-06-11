# Research: sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenFunctionInfo.h

Source group: `group-004863-c3b748c81f24`
Grouped report: `Docs/researches/groups/group-004863-c3b748c81f24_research.md`

## `sources/llvm-project/clang/lib/CIR/CodeGen/CIRGenFunctionInfo.h`

- **Purpose:** compact canonical representation of a lowered function signature for CIR codegen, including return type, argument types, variadic/required-argument rules, and a small amount of function-ext-info.
- **Important symbols/configuration:** `getNumPassObjectSizeParams` counts implicit ABI-relevant `pass_object_size` parameters from `FunctionProtoType::ExtParameterInfo`; `RequiredArgs` models whether a function permits optional args and, for variadics, how many formal+extra slots are required; `CIRGenFunctionInfo` is a `FoldingSetNode` plus `TrailingObjects<CanQualType>` storing return type in slot 0 and arg types after that; `Profile(...)` defines uniquing identity; `getExtInfo()` currently only reflects `noreturn` and hardcodes all other function ABI knobs to false/zero.
- **Dependencies:** Clang canonical types and function prototype metadata, `clang/CIR/ABIArgInfo.h`, LLVM `FoldingSet` and `TrailingObjects`.
- **Integration role:** this is the signature key used by CIR type arrangement/caching. It is what `CIRGenTypes` and call/definition lowering consult when turning AST function types into CIR `FuncType` plus ABI calling information.
- **Risks / sharp edges:** ABI support is intentionally incomplete here. `getReturnInfo()` always returns `cir::ABIArgInfo::getDirect()` behind a `MissingFeatures::abiArgInfo()` assertion, so real ABI coercion/sret/byval semantics are not modeled in this header yet; `getExtInfo()` drops most `FunctionType::ExtInfo` bits, so calling convention and related attributes are not preserved here; required-argument computation quietly folds in `pass_object_size` extras, which matters when debugging varargs mismatches.
- **Study notes:** this file is small but important: it shows CIR’s current signature model is still in an early stage. When tracing call lowering, compare uses of `CIRGenFunctionInfo` against the fuller Clang LLVM `CGFunctionInfo` to see what ABI features CIR has not implemented yet.
