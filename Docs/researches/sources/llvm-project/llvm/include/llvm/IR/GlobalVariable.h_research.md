# Research: sources/llvm-project/llvm/include/llvm/IR/GlobalVariable.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GlobalVariable.h`
- Purpose: declares `llvm::GlobalVariable`, a `GlobalObject`/ilist node representing a single global variable or constant, optionally with one initializer operand.
- Important symbols/configuration: constructors insert into a `Module` or before another global; `AllocMarker{1}` and custom `operator new/delete` enforce storage for exactly one operand; `Attrs`, `isConstantGlobal`, and `isExternallyInitializedConstant` carry semantic flags. Code model bits are packed into `GlobalValue` subclass data via `CodeModelShift/Mask`.
- Core APIs: initializer management (`hasInitializer`, `getInitializer`, `setInitializer`, `replaceInitializer`), legality helpers (`hasDefinitiveInitializer`, `hasUniqueInitializer`), storage semantics (`isConstant`, `isExternallyInitialized`), debug attachments (`addDebugInfo`, `getDebugInfo`), attribute plumbing, section heuristics (`hasImplicitSection`), code-model accessors, and alignment forwarding to `GlobalObject`.
- Dependencies: depends on `GlobalObject`, `Attributes`, intrusive list machinery, operand traits, `DataLayout`, debug metadata type `DIGlobalVariableExpression`, and module ownership APIs inherited from `GlobalValue`.
- Integration role: this is the IR node passes mutate for globals, initializers, alignment, custom sections, and debug attachments; bitcode writers/readers and codegen also consult its attributes and code-model/alignment state.
- Risks: declaration-vs-definition matters because `getInitializer()` asserts; weak/interposable/external-initialized globals are explicitly unsafe to rewrite as if they had a unique stable initializer; destructor/reset logic depends on operand count returning to 1 before `User::operator delete`.
- Study notes: the most important semantic split is between `hasDefinitiveInitializer()` and `hasUniqueInitializer()`; ODR and runtime external initialization make those differ. Also note that section-attribute helpers are string-key based, not enum based.
