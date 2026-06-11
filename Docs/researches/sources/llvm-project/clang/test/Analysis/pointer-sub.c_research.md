# Research: sources/llvm-project/clang/test/Analysis/pointer-sub.c

Source group: `group-005044-1ff6b4d1005e`
Grouped report: `Docs/researches/groups/group-005044-1ff6b4d1005e_research.md`

## `sources/llvm-project/clang/test/Analysis/pointer-sub.c`
- Purpose: broad semantic regression suite for `security.PointerSub` undefined-behavior detection.
- Important symbols/configuration: functions `f1`-`f12`; tests scalars treated as one-element arrays, arrays, VLAs, nested arrays, struct fields, aliases, unknown pointers, char-pointer reinterpretation, and member pointers from different base objects.
- Dependencies: `-analyzer-output=text-minimal`; also exposes frontend warnings for VLAs in `f4` via comments noting known `-Wpointer-arith` issues.
- Integration role: establishes the analyzer’s current provenance rules for when two pointers are considered into the same array/object versus unrelated storage.
- Risks: a mix of analyzer warnings and frontend warnings makes this file brittle across both subsystems. Several “no-warning” cases intentionally reflect conservative unknown handling (`f7`, `f10`, `f12`).
- Study notes: repeated `expected-note` annotations on declarations show the checker is supposed to pin blame to array/object definitions, not only subtraction expressions.
