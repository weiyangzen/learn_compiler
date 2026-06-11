# Research: sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-unknown-arch.cpp

Source group: `group-005790-547ca0dbd123`
Grouped report: `Docs/researches/groups/group-005790-547ca0dbd123_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/microsoft-abi-unknown-arch.cpp`
Purpose: defines a fallback expectation for Windows targets whose exact MSVC aggregate ABI is not characterized, here `ppc64-windows-msvc`. Important symbols are trivial/non-trivial aggregate `A`, member `B::foo`, and the check that the method uses explicit `sret` plus indirect param passing. Integration role: constrains “reasonable default” ABI lowering on unstudied architectures rather than exact MSVC matching; risk is accidental reuse of x86/x64-specific small-aggregate rules, and study note is that this file documents the conservative path: indirect return and indirect non-trivial argument.
