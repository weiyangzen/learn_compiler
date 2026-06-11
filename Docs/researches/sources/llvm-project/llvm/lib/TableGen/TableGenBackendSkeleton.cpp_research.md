# Research: sources/llvm-project/llvm/lib/TableGen/TableGenBackendSkeleton.cpp

Source group: `group-006397-b082d322bdc2`
Grouped report: `Docs/researches/groups/group-006397-b082d322bdc2_research.md`

## `sources/llvm-project/llvm/lib/TableGen/TableGenBackendSkeleton.cpp`
- Purpose: example/skeleton TableGen backend showing both class-based and direct-function emitter registration styles.
- Important symbols/configuration: `SkeletonEmitter` stores `const RecordKeeper &` and emits only a generated-file header in `run`; `OptClass<SkeletonEmitter> X` registers a class-style backend under `gen-skeleton-class`; `Opt Y` registers a direct callback under `gen-skeleton-entry`.
- Dependencies: depends on `llvm/TableGen/TableGenBackend.h`, `RecordKeeper`, and `raw_ostream`.
- Integration role: serves as a minimal template for new TableGen backends and demonstrates the registration API declared in `TableGenBackend.cpp`.
- Risks: intentionally a stub; it suppresses unused warnings with `(void)Records`, so no record traversal or validation exists here.
- Study notes: useful as the shortest path for understanding backend wiring before reading real emitters.
