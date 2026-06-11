# Research: sources/llvm-project/llvm/include/llvm/CAS/BuiltinUnifiedCASDatabases.h

Source group: `group-006167-d295c5456bf4`
Grouped report: `Docs/researches/groups/group-006167-d295c5456bf4_research.md`

## `sources/llvm-project/llvm/include/llvm/CAS/BuiltinUnifiedCASDatabases.h`
- Purpose: factories and validation entry points for paired on-disk `ObjectStore` + `ActionCache` instances built on unified builtin CAS storage.
- Key symbols: `createOnDiskUnifiedCASDatabases` and `validateOnDiskUnifiedCASDatabasesIfNeeded`.
- Integration/risk/study: validation API exposes recovery, forced validation, hash checking, and optional out-of-process validator path, which signals operational emphasis on corruption containment.
