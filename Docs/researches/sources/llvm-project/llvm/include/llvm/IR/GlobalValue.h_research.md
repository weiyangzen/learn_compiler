# Research: sources/llvm-project/llvm/include/llvm/IR/GlobalValue.h

Source group: `group-006202-a969819e07ba`
Grouped report: `Docs/researches/groups/group-006202-a969819e07ba_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/GlobalValue.h`
- Purpose: declares `llvm::GlobalValue`, the common IR base for globally definable symbols (`Function`, `GlobalVariable`, aliases/ifuncs). It models linkage, visibility, thread-local mode, DSO locality, partitions, sanitizer metadata, GUID generation, and module ownership.
- Important symbols/configuration: `LinkageTypes`, `VisibilityTypes`, `DLLStorageClassTypes`, `ThreadLocalMode`, `UnnamedAddr`, `SanitizerMetadata`, `GUID`, and `GlobalIdentifierDelimiter`. Bitfields pack most state into 32 bits plus `SubClassData`; subclasses also reuse `IntID` and subclass data storage.
- Core APIs: linkage/visibility predicates (`hasWeakODRLinkage`, `isInterposableLinkage`, `isDiscardableIfUnused`, `isWeakForLinker`), exact-definition checks (`isDefinitionExact`, `hasExactDefinition`), symbol identity helpers (`dropLLVMManglingEscape`, `getGlobalIdentifier`, `getGUID`), module/materialization hooks (`isMaterializable`, `materialize`, `removeFromParent`, `eraseFromParent`), and section/comdat/partition/sanitizer accessors.
- Dependencies: builds on `Constant`/`Value`, `PointerType`, `Module`, `DataLayout`, `Comdat`, `ConstantRange`, and LLVM’s casting/error infrastructure. Many behaviors are ABI-declared only here (`LLVM_ABI`), so semantics depend on out-of-line definitions elsewhere.
- Integration role: this is the semantic contract optimizers, LTO/ThinLTO, IR readers, and backends consult when deciding whether a symbol is exact, replaceable, local, materializable, omit-able from symbol tables, or needs special emission behavior.
- Risks: many transforms are unsafe if they confuse `isInterposable`, `mayBeDerefined`, `isDeclarationForLinker`, or `hasAtLeastLocalUnnamedAddr`; local linkage auto-forces default visibility/DLL storage; `setVisibility`/`setLinkage` can implicitly force DSO-local. Sanitizer metadata has shared backing-storage caveats called out explicitly.
- Study notes: track the distinction between “linker-weak”, “interposable”, and “may be derefined” because LLVM uses them for different optimization legality questions. Also note that `GlobalValue` itself is always a pointer-typed `Constant`; `ValueType` is the pointee type.
