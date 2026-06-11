# Research: sources/llvm-project/llvm/include/llvm/Support/BCD.h

Source group: `group-006231-f0ab3c151219`
Grouped report: `Docs/researches/groups/group-006231-f0ab3c151219_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/BCD.h`
Implements inline packed-BCD decoding into signed/unsigned integer results, with an overload that decodes from a POD value by reinterpret-casting its bytes. It is binary-format utility code with hard limits: up to 9 bytes because results are returned as `int64_t`. Risks are endianness/representation assumptions in the templated overload and limited validation of digit nibbles or sign nibbles beyond the documented cases.
