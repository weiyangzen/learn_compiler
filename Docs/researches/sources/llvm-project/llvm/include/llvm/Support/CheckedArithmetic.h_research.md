# Research: sources/llvm-project/llvm/include/llvm/Support/CheckedArithmetic.h

Source group: `group-006232-e67690ded611`
Grouped report: `Docs/researches/groups/group-006232-e67690ded611_research.md`

## `sources/llvm-project/llvm/include/llvm/Support/CheckedArithmetic.h`
- Purpose: header-only checked integer arithmetic wrappers that return `std::optional<T>` instead of silently overflowing.
- Important symbols: internal `checkedOp` builds `llvm::APInt` values from native integers, invokes an APInt overflow-reporting member (`sadd_ov`, `ssub_ov`, `smul_ov`, `uadd_ov`, `umul_ov`), and converts back with `getSExtValue()` or `getZExtValue()`.
- Configuration/constraints: enabled only for integral `T` with bit width `<= 64`; signed and unsigned APIs are split (`checkedAdd`/`checkedMul` vs `checkedAddUnsigned`/`checkedMulUnsigned`).
- Dependencies: strongly coupled to `llvm/ADT/APInt.h`; uses `<optional>` and `<type_traits>` SFINAE.
- Integration role: gives Support clients a uniform overflow-checked API without relying on compiler builtins.
- Risks/study notes: the helper lives in an anonymous namespace inside a header, so every translation unit gets its own internal-linkage copy; no divide/mod helpers exist here; 64-bit cap is explicit and should be remembered when reviewing arbitrary-precision code paths.
