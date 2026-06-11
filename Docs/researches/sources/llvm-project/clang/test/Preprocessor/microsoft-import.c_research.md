# Research: sources/llvm-project/clang/test/Preprocessor/microsoft-import.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/microsoft-import.c`
Purpose: verifies unsupported Microsoft `#import` of type libraries is diagnosed, including attribute lists on the directive. Important constructs are three `#import "pp-record.h"` forms with `no_namespace`, `auto_rename`, and `auto_search`. Integration role: checks preprocessor/frontend parsing of `#import` syntax in MS-compat mode while rejecting unsupported semantics. Study note: this is not about Objective-C `#import` include semantics; it is specifically the Microsoft type-library feature.
