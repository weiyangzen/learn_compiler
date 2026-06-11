# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/2009-02-13-zerosize-union-field-ppc.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/2009-02-13-zerosize-union-field-ppc.c`
Purpose: historical PowerPC layout test for zero-width bitfields inside unions with an aligned typedef; important symbols are `Foo __attribute__((aligned(32)))`, unions `a` and `b`, and `sizeof/__alignof__` calls; integration role would be checking ABI layout, but the file is `XFAIL: *`, so it currently documents a known-broken area rather than enforcing behavior; risk/study note: the grep heuristic is weak and the comment admits false matches around string GEPs.
