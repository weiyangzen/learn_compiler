# Research: sources/llvm-project/llvm/include/llvm/ADT/APFloat.h

Source group: `group-006150-cd513295ff4b`
Grouped report: `Docs/researches/groups/group-006150-cd513295ff4b_research.md`

## `sources/llvm-project/llvm/include/llvm/ADT/APFloat.h`
Purpose: declares LLVM’s arbitrary-precision floating-point model, used for target-independent constant folding, parsing, printing, and exact IEEE-like behavior across many formats.

Important symbols/configuration:
- `APFloatBase` centralizes enums and helpers: `Semantics`, `roundingMode`, `opStatus`, `fltCategory`, and `fltSemantics` queries.
- `fltSemantics` describes per-format ABI/layout details: exponent bounds, precision, storage width, NaN/Inf behavior, signedness, zero encoding, sign-bit position.
- Built-in semantics cover standard IEEE types plus PPC double-double, x87 extended, TF32, multiple FP8/FP6/FP4 microscaling variants.
- `detail::IEEEFloat` is the main implementation for most semantics; `detail::DoubleAPFloat` is the special two-component implementation for `PPCDoubleDouble`.
- `APFloat` is the public wrapper that dispatches through `APFLOAT_DISPATCH_ON_SEMANTICS` and a tagged union `Storage`.

Dependencies:
- Heavy dependence on `APInt` and `ArrayRef` for significand/int conversion and bignum arithmetic.
- Uses LLVM support types like `RoundingMode`, `Expected`, `raw_ostream`, `float128`.

Integration role:
- This is the floating-point constant engine used by frontends, optimizers, IR constant evaluation, intrinsic lowering, and textual parsing/printing.
- Header-level inlines expose IEEE min/max variants (`minnum`, `maximum`, etc.), `ilogb`, `scalbn`, `frexp`, and bitcast/conversion helpers.

Risks:
- Semantics dispatch relies on pointer identity of global `fltSemantics` singletons; misuse with ad hoc semantics objects would be dangerous.
- PPC double-double remains partially transitional: `S_PPCDoubleDoubleLegacy` exists as a fallback and comments explicitly call it inaccurate.
- `APFloat` equality and hashing intentionally distinguish bitwise cases like `+0` vs `-0`; callers must choose `compare` vs `bitwiseIsEqual` carefully.
- Many APIs assert equal semantics between operands; cross-format arithmetic requires explicit `convert()` first.

Study notes:
- Read `fltSemantics`, then `IEEEFloat` public API, then `APFloat` forwarding layer.
- The header documents subtle non-IEEE formats well; this matters for ML/accelerator FP8 behavior and NaN encoding differences.
- Inline helpers near the end show the intended public semantic model better than the private implementation details.
