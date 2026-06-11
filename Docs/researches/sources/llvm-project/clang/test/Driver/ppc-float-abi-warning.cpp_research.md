# Research: sources/llvm-project/clang/test/Driver/ppc-float-abi-warning.cpp

Source group: `group-005815-daf40665f553`
Grouped report: `Docs/researches/groups/group-005815-daf40665f553_research.md`

## `sources/llvm-project/clang/test/Driver/ppc-float-abi-warning.cpp`
Warns when the selected PPC float ABI and C++ standard library/toolchain are incompatible. Visible knobs are `-mabi=ieeelongdouble|ibmlongdouble`, `-stdlib=libstdc++|libc++`, toolchain paths, and `-Wno-unsupported-abi`; integration role is user-facing diagnostics based on toolchain/library capability rather than pure target legality. Study note: the test encodes that the warning is toolchain-sensitive, not unconditional.
