# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/stdarch-test/Cargo.toml

## Purpose
This manifest defines `stdarch-test`, a support crate that powers `#[assert_instr]` and related intrinsic test infrastructure.

## Important APIs/Data Structures
- Path dependencies on `assert-instr-macro` and `simd-test-macro`.
- Runtime dependencies `cc`, `lazy_static`, `rustc-demangle`, and `cfg-if`.
- Target-specific dependency `wasmprinter = "=0.2.6"` for `wasm32`.

## Control Flow
The manifest splits host disassembly support from wasm disassembly support using target-specific dependencies. The exact pinned `wasmprinter` version is a deliberate stability choice for text-format-sensitive assertions.

## Dependencies
- Internal macro crates and a handful of runtime helpers.

## Integration Points
Generated tests and hand-written intrinsic tests import this crate to assert codegen and to gate tests by runtime SIMD availability.

## Risks
- Tooling assumptions such as `objdump`, `otool`, or `dumpbin` availability live in the source, but the manifest’s pinned `wasmprinter` shows that text-output drift is a known risk.

## Test/Build Signals
The manifest itself documents why the wasm dependency is pinned, which is a direct build-signal about CI fragility around disassembly output formats.
