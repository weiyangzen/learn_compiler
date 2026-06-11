# Research: sources/llvm-project/clang/test/Driver/cxx-abi-flag.cpp

Source group: `group-005807-45a488f6b128`
Grouped report: `Docs/researches/groups/group-005807-45a488f6b128_research.md`

## `sources/llvm-project/clang/test/Driver/cxx-abi-flag.cpp`
- Purpose: confirms `-fc++-abi=` is passed through to `cc1`.
- Important config: values `itanium`, `fuchsia`, `microsoft` paired with matching targets.
- Integration role: C++ ABI selection passthrough regression.
- Risk/study note: minimal but ABI-relevant.
