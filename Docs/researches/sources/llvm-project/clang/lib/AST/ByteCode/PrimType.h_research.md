# Research: sources/llvm-project/clang/lib/AST/ByteCode/PrimType.h

Source group: `group-004825-c6092493b605`
Grouped report: `Docs/researches/groups/group-004825-c6092493b605_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/PrimType.h`
Defines the interpreter’s primitive-type universe and the macro dispatch system used across the VM. It includes `PrimType`, `OptPrimType`, `CastKind`, helpers like `isIntegerType`/`needsAlloc`, the `PrimConv` enum-to-type mapping, `primSize`, `align`, and the `TYPE_SWITCH` family of macros.

Integration role: this header is the type ABI shared by bytecode emission, stack storage, descriptors, pointer logic, and arithmetic code. Risks/study notes: enum ordering is semantically meaningful for helper predicates, and the pervasive macro dispatch makes mistakes here global rather than local.
