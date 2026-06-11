# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-shutdown-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-shutdown-construct.cpp`
Printer regression for `#pragma acc shutdown`, mirroring the `init` coverage. It verifies normalized output for wildcard and named `device_type`, optional `device_num`, and optional `if`; study note: this file exists mainly so init/shutdown printer paths cannot diverge silently.
