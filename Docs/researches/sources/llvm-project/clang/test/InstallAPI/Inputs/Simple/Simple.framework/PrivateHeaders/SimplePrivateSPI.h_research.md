# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivateSPI.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/PrivateHeaders/SimplePrivateSPI.h`
Purpose: additional private SPI header exporting `extern int otherFrameworkSPI;`. Integration role: separate SPI-only symbol source for private-header scanning. ABI note: again trivial source, but it exists specifically to partition private interface emission.
