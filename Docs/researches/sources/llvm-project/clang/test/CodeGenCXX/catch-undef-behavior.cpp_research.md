# Research: sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior.cpp

Source group: `group-005782-3e53439eb61b`
Grouped report: `Docs/researches/groups/group-005782-3e53439eb61b_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/catch-undef-behavior.cpp`
- Purpose: large CodeGen regression matrix for UBSan/CFI-related undefined-behavior checks in C++.
- Key pieces: `reference_binding`, `member_access`, shifts, missing return, invalid bool/enum loads, downcasts, array/vector/string bounds, function sanitizer, virtual-base object-size checks, various CFI-adjacent cases, nothrow/throwing `new`, lambda `this` alignment, and `CopyValueRepresentation` cases.
- Integration / risks / study notes: this file is a core integration test for emitted checks, handler selection, cache-based vptr validation, alignment/objectsize logic, and suppression rules; very brittle to IR structure, handler names, target bit-width, and hash constants.
