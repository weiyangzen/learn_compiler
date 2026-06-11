# Research: sources/llvm-project/clang/test/Driver/arc.c

Source group: `group-005804-93a01b56ec26`
Grouped report: `Docs/researches/groups/group-005804-93a01b56ec26_research.md`

## `sources/llvm-project/clang/test/Driver/arc.c`
Purpose: validates ObjC ARC diagnostics: legacy runtime rejection on old Apple targets, OS X pre-10.6 rejection, and no ARC diagnostic for non-ObjC source kinds. Integration role: language-mode-sensitive driver/frontend diagnostic coverage. Study note: the `# foo` line is intentionally invalid preprocessing text to prove the correct error path wins or does not win depending on source language.
