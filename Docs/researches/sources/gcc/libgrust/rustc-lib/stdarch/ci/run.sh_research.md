# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/run.sh

## Purpose
Acts as the main CI execution script for building and testing `stdarch` crates across many targets, honoring environment switches for no-std, no-run, extra target features, and assert-instruction behavior.

## Important APIs/data structures
- Required `TARGET` env var
- Derived `RUSTFLAGS` adjustments for i586/i686 relocation model and MIPS fast-isel disabling
- Helper `cargo_test(manifest_args, test_args)` that chooses `cargo test` or `cargo build` based on `NORUN`
- Manifest shortcuts: `CORE_ARCH`, `STD_DETECT`, `STDARCH_EXAMPLES`
- Feature toggles via env: `NOSTD`, `NORUN`, `STDARCH_DISABLE_ASSERT_INSTR`, `STDARCH_TEST_EVERYTHING`

## Control flow
The script validates `TARGET`, adjusts `RUSTFLAGS` for specific target families, prints diagnostic environment values, then runs `cargo_test` for `core_arch` release builds and, when std is available, multiple `std_detect` feature combinations plus the examples crate. A second `case` adds extra target-feature builds for x86, wasm32, mips64, and powerpc64 variants. If execution is allowed, it also runs tests inside `examples/` and a sample `cargo run --release hex`.

## Dependencies
- Requires Cargo, Rust target support, and the workspace manifests.
- Depends on environment setup performed by CI jobs or Docker wrappers.

## Integration points
- Core execution engine behind both direct and Docker-based CI flows.
- Interacts closely with `assert-instr` gating, `std_detect` feature coverage, and the examples crate.

## Risks
- Heavy reliance on env vars means misconfiguration can silently skip intended coverage.
- Target-specific `RUSTFLAGS` workarounds encode historical compiler bugs and may become stale.
- Running both build-only and run-enabled paths in one script increases branching complexity.

## Test/build signals
- High-signal script for actual crate compilation and test execution across feature combinations.
- Printed environment diagnostics help localize CI configuration problems.
