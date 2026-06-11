# Research: sources/llvm-project/clang/test/Index/pch-from-libclang.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/pch-from-libclang.c`
Purpose: check interoperability between PCH files created by libclang and then consumed by clang, and vice versa. The test also exercises compiler-errors-in-PCH handling.

Important symbols/configuration: split header/body via `HEADER`, intentional bad declaration `undeclared_type`, `c-index-test -write-pch`, clang `-include`, matching module cache path, fixed triple, `-fallow-pch-with-compiler-errors`, and Darwin-only requirement/XFAIL. Dependencies are PCH format compatibility, module context hashing, and detailed preprocessing record behavior. Risk is high environmental sensitivity: comments explicitly note path normalization/resource-dir hash matching.

Study notes: the runtime assertion is a `MemberRefExpr=x` in the body, proving the reused PCH still yields usable AST/index data despite originating from a different producer.
