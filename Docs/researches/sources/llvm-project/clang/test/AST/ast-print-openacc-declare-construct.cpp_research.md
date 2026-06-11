# Research: sources/llvm-project/clang/test/AST/ast-print-openacc-declare-construct.cpp

Source group: `group-005032-fa165dc8303b`
Grouped report: `Docs/researches/groups/group-005032-fa165dc8303b_research.md`

## `sources/llvm-project/clang/test/AST/ast-print-openacc-declare-construct.cpp`
Verifies AST printing for `#pragma acc declare` on globals, namespace members, static data, locals, parameters, and externs. Key configurations are `deviceptr`, `copyin`, `create(zero: ...)`, `present`, `device_resident`, and `link`; its integration role is to preserve source-faithful printing across declaration contexts, with risk around scope qualification and attribute attachment points.
