# Research: sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-back-references.cpp

Source group: `group-005788-d39de060ea06`
Grouped report: `Docs/researches/groups/group-005788-d39de060ea06_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/mangle-ms-back-references.cpp`
Purpose: focused MS backreference suite over ordinary parameters, structs, function pointers, namespace names, statics, reference-temporary names, and thread-safe-static helper names. Important symbols include `NS::RT1`, `f1`-`f7`, `g1`-`g4`, `h1`-`h3`, `ManyParams`, and `NS::TSS0::singleton`. Integration role: protects backref emission without colliding with compiler-generated `$RT` and `$TSS` helper spellings. Risk/study: synthetic internal names share the same namespace as user spellings, so cache pollution matters.
