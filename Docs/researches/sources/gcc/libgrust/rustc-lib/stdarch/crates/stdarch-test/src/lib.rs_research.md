# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-test/src/lib.rs

## Purpose
This crate provides the runtime half of the `stdarch` intrinsic test system: it disassembles the current binary once, re-exports test macros, and asserts that specific functions compile down to expected instructions.

## Important APIs/Data Structures
- Re-exports from `assert_instr_macro` and `simd_test_macro`.
- `lazy_static! { static ref DISASSEMBLY: HashSet<Function> }`.
- `Function { name, instrs }`.
- `assert(_fnptr, fnname, expected)`.
- `assert_skip_test_ok(name)`.
- `_DONT_DEDUP` static used by macro-generated shims.

## Control Flow
At startup the crate selects `wasm` or native `disassembly` support via `cfg_if!` and populates `DISASSEMBLY` lazily. `assert` looks up the named shim function, trims trailing `nop`s, treats `nop` expectations as compile-away cases, checks whether any instruction starts with the expected mnemonic, and rejects cases with too many instructions or suspicious `call` instructions that imply failed inlining. Instruction-count limits are tuned by environment variable or built-in exceptions for known complex intrinsics.

## Dependencies
- Internal proc-macro crates.
- `lazy_static`, `cfg-if`, `rustc-demangle`, `cc`.
- Standard collections, env, and atomics.

## Integration Points
Generated intrinsic tests call into `assert` through `#[assert_instr]`. The crate also coordinates with `simd_test` macros that skip tests when the runtime CPU lacks required features.

## Risks
- Instruction assertions are heuristic and sensitive to backend codegen changes.
- Platform disassembly quirks and inlining behavior can cause false failures.
- The global disassembly snapshot assumes the binary is inspectable at runtime.

## Test/Build Signals
Environment knob `STDARCH_ASSERT_INSTR_LIMIT` and many special-case instruction limits show active maintenance against backend drift and ABI-specific codegen noise.
