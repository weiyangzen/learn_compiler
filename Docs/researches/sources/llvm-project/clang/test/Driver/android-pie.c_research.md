# Research: sources/llvm-project/clang/test/Driver/android-pie.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/android-pie.c`
Purpose: checks that Android targets default to `-pie`, allow user override with `-no-pie`, and suppress PIE under `-static`, `-shared`, or `-r`. Integration role: protects Android linker default policy across several triples. Risk is mostly policy drift with Android platform defaults.
