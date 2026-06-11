# Research: sources/llvm-project/clang/test/Driver/codeview-column-info.c

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/codeview-column-info.c`
- Purpose: checks that CodeView debug mode defaults to `-gno-column-info`, except when explicitly overridden.
- Important config: covers `%clang`, `%clangxx`, `%clang_cl`, `/Z7`, `-gcodeview`, and `-gcolumn-info`; `COLUMN-NOT` ensures explicit column-info suppresses the auto-disable.
- Integration role: Windows debug-info policy test across GCC-style and CL-style drivers.
- Risk/study note: sensitive to default debug flag layering, especially when extra options like sample-profile use are present.
