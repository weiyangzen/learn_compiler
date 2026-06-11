# Research: sources/llvm-project/clang/include/clang/Sema/TemplateInstCallback.h

Source group: `group-004812-6b312b24d08c`
Grouped report: `Docs/researches/groups/group-004812-6b312b24d08c_research.md`

## `sources/llvm-project/clang/include/clang/Sema/TemplateInstCallback.h`
Defines the callback interface for observing template instantiation events and small forwarding helpers over callback collections. The core abstraction is `TemplateInstantiationCallback` with `initialize`, `finalize`, `atTemplateBegin`, and `atTemplateEnd`; the free template functions simply iterate a container of callback pointers and forward if non-null. Dependency-wise it only needs `Sema.h`; integration is as an instrumentation/observer seam for code-synthesis activity. Risks are callback side effects and lifecycle ordering, since hooks run during sema template instantiation and can perturb performance or reentrancy if misused.
