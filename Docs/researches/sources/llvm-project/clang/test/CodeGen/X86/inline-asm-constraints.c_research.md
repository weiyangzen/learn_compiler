# Research: sources/llvm-project/clang/test/CodeGen/X86/inline-asm-constraints.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/inline-asm-constraints.c`
Validates x86 inline-asm constraint lowering for vector registers and addressing forms across baseline SSE, AVX, and AVX512-capable CPUs. Important symbols are the hand-written vector typedefs and functions exercising `"=v"`, `"=Yz"`, `"p"`, and `"Ws"` constraints, plus `%a0` address formatting in `test_a_p`; checks target the exact LLVM inline-asm signatures and operand coercions.

This integrates Clang’s asm parser, constraint classification, and target register-class selection, especially for XMM/YMM/ZMM and symbolic/address operands. Risks are that IR string checks are fragile and do not prove executable correctness, but study note: `testXMM/testYMM/testZMM` and `test_Ws` are the clearest minimal examples of how uncommon x86 constraints surface in LLVM IR.
