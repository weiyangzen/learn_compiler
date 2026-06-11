# Research: sources/llvm-project/clang/lib/AST/ByteCode/Integral.h

Source group: `group-004822-4c83cde26bad`
Grouped report: `Docs/researches/groups/group-004822-4c83cde26bad_research.md`

## `sources/llvm-project/clang/lib/AST/ByteCode/Integral.h`
Purpose: Defines fixed-width integral wrapper types for common machine-sized integer primitives and several address-like integral kinds.

Important symbols/configuration: `Integral<Bits,Signed>` stores either numeric `ReprT`, pointer-plus-offset, or address-label-difference, distinguished by `IntegralKind`; supports APValue conversion for address-like forms, arithmetic/bitwise ops, truncation, shifts, comparisons, count-leading-zeros, and memory bitcasting. `Repr` specializations map bit widths to C++ host types.

Dependencies: Uses Clang `APValue`, `CharUnits`, comparison categories, `Descriptor`, `InterpBlock`, `Primitives.h`, LLVM `APInt`/`APSInt`, and `AddrLabelExpr`.

Integration role: Represents most fixed-size integer `PrimType`s efficiently and also carries encoded addresses used in constant-evaluation semantics.

Risks: Only widths >= 16 are allowed here; 8-bit forms appear handled elsewhere. The union-based representation relies on `IntegralKind` discipline; numeric-only methods assert `isNumber()`. Some operations do not check UB beyond helper calls like `CheckAddUB`.

Study notes: The address-like cases explain why “integral” VM values can sometimes convert to lvalue APValues instead of plain integers.
