# Research: sources/llvm-project/llvm/include/llvm/Transforms/Utils/ModuleUtils.h

Source group: `group-006247-7a5b6a7e3f2a`
Grouped report: `Docs/researches/groups/group-006247-7a5b6a7e3f2a_research.md`

## `sources/llvm-project/llvm/include/llvm/Transforms/Utils/ModuleUtils.h`
Purpose: broad module-manipulation toolkit for ctor/dtor arrays, sanitizer ctor creation, KCFI typing, naming anonymous globals, used-list edits, comdat filtering, unique-module ID generation, embedding buffers, and ifunc lowering. Important symbols include `appendToGlobalCtors/Dtors`, `transformGlobalCtors/Dtors`, `declareSanitizerInitFunction`, `createSanitizerCtor*`, `appendToUsed`, `removeFromUsedLists`, `filterDeadComdatFunctions`, `getUniqueModuleId`, `embedBufferInModule`, and `lowerGlobalIFuncUsersAsGlobalCtor`. Dependencies cover `Module`, `Function`, `GlobalValue`, `GlobalIFunc`, `MemoryBufferRef`, alignment, and function refs. Risk/study note: this header is ABI-relevant because many helpers change global initialization/linkage metadata; callers must be precise about used-list and ifunc semantics.
