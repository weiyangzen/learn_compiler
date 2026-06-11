# Research: sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchLASX.def

Source group: `group-004784-1f90726eb82d`
Grouped report: `Docs/researches/groups/group-004784-1f90726eb82d_research.md`

## `sources/llvm-project/clang/include/clang/Basic/BuiltinsLoongArchLASX.def`
Purpose: large builtin registry for LoongArch LASX vector intrinsics. It enumerates SIMD integer, saturating, widening/narrowing, permute, load/store, floating-point, compare, mask, cast, and helper builtins exposed by Clang.

Important symbols/configuration:
- Uses `TARGET_BUILTIN(name, type, attrs, feature)` throughout, with feature usually `"lasx"` and occasionally `"lasx,frecipe"`.
- Type encodings directly model vector shapes, for example `V32Sc`, `V16s`, `V8i`, `V4LLi`, `V8f`, `V4d`; these correspond to 256-bit LASX vectors with different element widths.
- Naming is systematic: families repeat across signed/unsigned, immediate/non-immediate, even/odd lane, widening/narrowing, saturating, and floating-point variants.
- The file also includes utility builtins for reinterpret/cast/concat/extract/insert across 128-bit halves, not just direct ISA operations.

Dependencies and integration role:
- This is a declarative frontend database consumed by Clang builtin machinery and tied to LoongArch LASX target-feature enablement.
- The exact type strings are ABI- and semantic-critical because they define the C/C++ signature of each intrinsic.
- It complements the smaller base LoongArch builtin file: base handles scalar/system operations, this file handles LASX SIMD exposure.

Risks:
- The sheer volume makes consistency drift likely: signedness, immediate type (`Ii` vs `IUi`), vector element width, or return-type mistakes can hide in repetitive families.
- Closely related families such as `xvssr*`, `xvsr*`, `xvaddw*`, `xvmulw*`, and float compare modes are especially prone to copy/paste errors.
- Helper builtins like loads/stores, lane insert/extract, and cast/concat operations are frontend-facing conveniences; if their signatures diverge from expected user headers, diagnostics and overload resolution can become confusing.

Study notes:
- Best read by opcode family rather than top-to-bottom: arithmetic, widen/narrow, shifts/rotates, comparisons, floating-point, memory, then vector utility helpers.
- The naming convention is the main index into the file; once one family is understood, nearby families usually differ only by signedness, lane width, or immediate form.
- Compared with the Hexagon `.td` file, this one is flatter: it relies less on higher-level class abstractions and more on repeated macro entries.
