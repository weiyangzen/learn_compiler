# Research: sources/llvm-project/clang/lib/Basic/Targets/SystemZ.cpp

Source group: `group-004855-ade32cdd4105`
Grouped report: `Docs/researches/groups/group-004855-ade32cdd4105_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/SystemZ.cpp`
- Purpose: Implements `SystemZTargetInfo` runtime behavior for Clang’s SystemZ target: builtin registration, asm constraint validation, CPU/ISA revision mapping, feature queries, minimum global alignment, and predefined macros.
- Important symbols/configuration: `BuiltinInfos` / `PrefixedBuiltinInfos` come from `BuiltinsSystemZ.inc`; `GCCRegNames` and `GCCAddlRegNames` define user-visible register spellings; `ISARevisions` maps both `archN` and marketing names like `z15`/`z17`; `validateAsmConstraint` supports register, immediate, memory, and `@cc` flag-output constraints.
- Dependencies/integration: Bridges target state from `SystemZ.h` into frontend-visible behavior via `MacroBuilder`, `TargetBuiltins`, and `TargetInfo` hooks. `getTargetBuiltins()` exposes both unprefixed and `__builtin_s390_` prefixed builtin namespaces.
- Risks/study notes: Macro emission depends on feature booleans populated elsewhere (`HasTransactionalExecution`, `HasVector`, `Opts.ZVector`); `__TARGET_LIB__` formatting is z/OS-version-sensitive; asm constraint parsing has several target-specific 2-letter forms (`ZQ`/`ZR`/`ZS`/`ZT`) worth tracing alongside backend expectations.
