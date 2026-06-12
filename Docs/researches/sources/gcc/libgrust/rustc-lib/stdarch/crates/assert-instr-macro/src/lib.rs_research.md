# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/assert-instr-macro/src/lib.rs

## Purpose
Implements the `#[assert_instr]` attribute macro that augments intrinsic test functions with extra test shims used to inspect generated assembly and verify the presence of expected instructions.

## Important APIs/data structures
- Procedural macro entry point `assert_instr(attr, item)`
- Parsed config struct `Invoc { instr, args }`
- Helper wrapper `Append<T>` for replaying filtered attributes into generated tokens
- `syn` parsing of item functions and attribute arguments
- Generated identifiers for assertion tests and no-mangle shims
- Environment gate `STDARCH_DISABLE_ASSERT_INSTR` and compile-time `cfg!(optimized)`

## Control flow
The macro parses its arguments into an instruction name plus optional argument substitutions, parses the attached item, ensures it is a function, and short-circuits by returning the original item unchanged when optimization is off or assertion testing is disabled. Otherwise it synthesizes a unique shim function carrying target-related attributes, optional ABI adjustment for Windows, and anti-dedup side effects. It then emits a companion `#[test]` function that references the shim to keep it alive and calls `::stdarch_test::assert(...)` with the shim address and expected instruction string.

## Dependencies
- Depends on `proc_macro`, `proc_macro2`, `quote`, and `syn`.
- Integrates with downstream `stdarch_test` support code and `llvm_asm!`.
- Reads environment state during macro expansion.

## Integration points
- Central infrastructure for the many `#[cfg_attr(test, assert_instr(...))]` annotations across `core_arch`.
- Preserves target-feature attributes from the source function and rewrites ABI details for Windows compatibility.

## Risks
- Highly sensitive to Rust AST shape, ABI conventions, and optimizer/codegen behavior.
- Uses inline assembly and anti-mergefunc tricks that are intentionally low-level and potentially brittle.
- If the macro misparses argument patterns or generated names collide unexpectedly, downstream instruction tests fail in opaque ways.

## Test/build signals
- Downstream intrinsic tests are the effective signal for this macro’s correctness.
- Conditional emission behavior means build profile and env configuration materially affect coverage.
