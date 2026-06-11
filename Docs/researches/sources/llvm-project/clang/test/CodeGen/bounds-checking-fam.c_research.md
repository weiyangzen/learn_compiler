# Research: sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/bounds-checking-fam.c`
Purpose: matrix test for array-bounds sanitizer behavior on flexible-array-like members under `-fstrict-flex-arrays=0..3`, in both C and C++. Key records are `Incomplete`, `Zero`, `One`, `Two`, `Three`, union variants, macro-sized `Macro`, plus C++ non-standard-layout/template cases; each accessor checks whether `__ubsan_handle_out_of_bounds_abort` is emitted. Integration role: defines Clang’s policy for when trailing constant-size arrays are treated as flexible and exempt from bounds checks. Risk/study note: the strictness ladder is the main study point: `[0]` is most permissive, `[3]` treats only true incomplete arrays as flexible.
