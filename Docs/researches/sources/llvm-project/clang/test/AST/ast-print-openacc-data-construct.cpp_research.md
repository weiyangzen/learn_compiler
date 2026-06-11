# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-data-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-data-construct.cpp`
Printer test for OpenACC data-region directives: `data`, `enter data`, `exit data`, and `host_data`, with `-Wno-source-uses-openacc` and deprecated-alias suppression enabled. It checks canonical clause spelling for `copy*`, `present*`, `no_create`, `deviceptr/attach/detach/delete`, `async/wait/finalize/if_present`, using `Var`, `i`, `iPtr`, `array`, `arrayPtr`; study note is that this file separates region-style data directives from compute directives, and risks cluster around clause reordering/normalization.
