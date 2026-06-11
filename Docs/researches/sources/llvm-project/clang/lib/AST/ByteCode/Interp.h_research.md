# Research: sources/llvm-project/clang/lib/AST/ByteCode/Interp.h

Source group: `group-004823-4737522b5237`
Grouped report: `Docs/researches/groups/group-004823-4737522b5237_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Interp.h`
Purpose: main interpreter interface and inline opcode library. It declares cross-file runtime helpers and defines a large set of template/inlined opcode implementations for arithmetic, loads/stores, casts, pointer arithmetic, comparisons, allocation, lifetime, and returns.

Important symbols/configuration:
- `PRESERVE_NONE`: selectively enabled ABI/perf attribute, disabled on AArch64, i386, or ASan builds.
- Return path: `Ret<>`, `RetVoid`, `cleanupAfterFunctionCall`.
- Arithmetic families: `Add`, `Sub`, `Mul`, `Div`, `Rem`, `Neg`, `BitAnd/Or/Xor`, `Shl/Shr`, fixed-point and floating variants.
- Mutation families: `Inc*`, `Dec*`, `Store*`, `Init*`, `Activate*`.
- Access families: `GetLocal/Param/Global`, `GetField`, `GetPtr*`, `Load`, `ArrayElem*`, `Memcpy`.
- Cast families: `Cast`, `CastAP/APS`, `CastFP`, pointer/integer/fixed-point conversions, `BitCastPrim`, `BitCast`.
- Comparison families: `EQ/NE/LT/LE/GT/GE`, `CMP3`, pointer/member-pointer specializations.
- Allocation/speculation helpers: `Alloc`, `AllocN`, `AllocCN`, `Free`, `StartSpeculation`, `EndSpeculation`, `PushIgnoreDiags`, `PopIgnoreDiags`.
- Serialized operand decoding: `ReadArg<T>` specializations for `Floating`, `IntegralAP`, `FixedPoint`.

Dependencies:
- Pulls in nearly the full VM surface: primitive value wrappers, `InterpState`, `InterpFrame`, `InterpStack`, `Program`, `DynamicAllocator`, bitcast helpers, member pointers, AST types, and LLVM AP types.

Integration role:
- Acts as the shared implementation substrate for generated opcode dispatchers from `Opcodes.inc`. `Interp.cpp` supplies the dispatcher loop; this header supplies most concrete opcode bodies.
- Also functions as the interpreter’s public internal API boundary for other bytecode components.

Risks:
- Template-heavy, inline-heavy design increases compile-time and makes behavior changes easy to duplicate across many codepaths.
- Many helpers assume prior validation (`CheckLoad`, `CheckConst`, `CheckRange`) before dereference or mutation; misuse can silently break invariants.
- Manual ownership copying for AP values and member-pointer paths is easy to overlook.
- Pointer and comparison rules encode standard-specific corner cases directly in opcode helpers.

Study notes:
- The comment blocks segment the opcode families well; use them as an index.
- For a specific opcode, find its helper here, then see how `Opcodes.inc` dispatches into it.
- `ReadArg<>` is important for understanding how immediate operands are serialized into bytecode.
- Pointer-specialized comparison and cast helpers are some of the most semantics-dense code in the file.
