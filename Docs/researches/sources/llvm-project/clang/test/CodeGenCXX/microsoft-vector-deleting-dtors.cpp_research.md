# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors.cpp

Source group: `group-005791-4fdc352ebf46`
Grouped report: `Docs/researches/groups/group-005791-4fdc352ebf46_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-vector-deleting-dtors.cpp`
Purpose: full behavioral test for MS vector deleting destructor ABI, delete[] lowering, alias-vs-definition choices, array cookies, class-specific delete, and ABI-compat mode changes (`??_E` vs older `??_G`). Important symbols include `Bird/Parrot`, `JustAWeirdBird`, `HasOperatorDelete`, `Derived`, and template `S<AllocatedAsArray[1][3]>`. Dependencies/integration: heavily tied to x86/x64 Windows codegen and runtime delete entry points `??_V`/`??3`; also checks `-fclang-abi-compat=21`. Risks/study notes: dense but canonical reference for the implicit flag parameter bits, cookie math, and when devirtualization is not permitted.
