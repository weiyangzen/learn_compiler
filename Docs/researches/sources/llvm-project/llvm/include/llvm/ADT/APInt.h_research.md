# Research: sources/llvm-project/llvm/include/llvm/ADT/APInt.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/APInt.h`
Purpose: declares LLVM’s arbitrary-precision integer type, the foundational constant integer/bignum facility for IR semantics and for other ADTs like `APFloat`.

Important symbols/configuration:
- `APInt` stores either one inline `uint64_t` or heap-backed words (`pVal`), with fixed `BitWidth`.
- Public API spans construction, arithmetic, bitwise ops, shifts/rotates, comparisons, resizing (`trunc`, `sext`, `zext`), conversion, string I/O, and math helpers.
- `APIntOps` adds higher-level algorithms: averages, extended multiply, power, GCD, funnel shifts, carry-less multiply, rounding division, quadratic wrap solver.
- Static `tc*` routines are the low-level word-array primitives shared by `APInt` and `APFloat`.

Dependencies:
- Uses LLVM support utilities like `MathExtras`, `float128`, `DenseMapInfo`, `FoldingSetNodeID`, `raw_ostream`.
- Exposes raw-word access and word-based helpers for other subsystems.

Integration role:
- This is the integer semantics core for constant evaluation, IR attributes, target-independent codegen utilities, hashing, and serialization helpers.
- `APFloat` depends directly on `APInt::WordType` and the `tc*` bignum routines.

Risks:
- Most binary operations assert identical bit widths; callers must normalize widths explicitly.
- Zero-bit integers are supported, but many “signed” concepts are undefined there; code must respect documented edge cases.
- Inline fast paths and slow-case split mean behavior is centralized, but performance-sensitive callers should still understand single-word vs multiword costs.
- `bitsToFloat`/`bitsToDouble` are raw reinterpretations, not numeric conversions.

Study notes:
- Start with storage invariants and width rules; they explain most API behavior.
- The `tc*` section is especially important for understanding how LLVM reuses APInt as a generic bignum backend.
- Compare signed/unsigned pairs (`sdiv`/`udiv`, `slt`/`ult`) carefully; value storage is always unsigned, interpretation is contextual.
