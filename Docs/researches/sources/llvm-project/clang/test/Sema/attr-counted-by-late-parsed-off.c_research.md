# Research: sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-off.c

Source group: `group-006048-b2057e6615c2`
Grouped report: `Docs/researches/groups/group-006048-b2057e6615c2_research.md`

## `sources/llvm-project/clang/test/Sema/attr-counted-by-late-parsed-off.c`
Purpose: checks that `counted_by` needs late attribute parsing when the count field appears after the annotated member. The `NEEDS_LATE_PARSING` switch flips between a failing declaration order and a succeeding one. Integration role: small focused guard against parser-order regressions in delayed attribute evaluation. Risk/study note: this file isolates name lookup timing, not pointee-type legality.
