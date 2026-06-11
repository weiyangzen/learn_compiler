# Research: sources/llvm-project/llvm/include/llvm/Support/BuryPointer.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/BuryPointer.h`
Declares `BuryPointer` helpers to intentionally leak objects while suppressing leak-detector false positives by storing globally visible references. It depends only on `Compiler.h` and `<memory>` and is aimed at short-lived tools that prefer exit-time OS cleanup. Risk is obvious operational debt: this is sanctioned leaking and should not bleed into long-lived processes.
