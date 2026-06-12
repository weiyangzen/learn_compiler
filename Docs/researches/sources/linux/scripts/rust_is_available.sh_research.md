# Research: sources/linux/scripts/rust_is_available.sh

## Purpose
`rust_is_available.sh` verifies that the Rust toolchain available to Kbuild is suitable for building kernel Rust code. It checks `rustc`, `bindgen`, `libclang`, optional Clang version alignment, and Rust standard-library source availability.

## Important APIs/Data Structures
The script requires environment variables `RUSTC`, `BINDGEN`, and `CC`; optionally uses `KRUSTFLAGS` and `RUST_LIB_SRC`; and reads minimum versions through `scripts/min-tool-version.sh`. `get_canonical_version()` converts `x.y.z` into a sortable numeric form with extra room for future Rust minor versions. `warning` drives the `EXIT` trap that prints documentation on warnings or failures.

## Control Flow
It first rejects direct use without Kbuild environment, then verifies command availability. It parses `rustc --version`, `bindgen --version`, and bindgen's stderr from processing `rust_is_available_bindgen_libclang.h`. If `CC` is detected as Clang through `cc-version.sh`, it warns when Clang and bindgen's libclang differ. Finally it checks for `core/src/lib.rs` under either `RUST_LIB_SRC` or rustc's sysroot source tree.

## Dependencies
It depends on POSIX shell, `sed`, `dirname`, `command -v`, `cc-version.sh`, `min-tool-version.sh`, `rustc`, `bindgen`, a C compiler, and libclang diagnostic output.

## Integration Points
Kbuild's `rustavailable` target and Rust build enablement use this as a gating diagnostic. The companion Python test file validates its behavior.

## Risks
Version parsing is intentionally strict and may reject unusual tool output. Libclang detection depends on warning text produced from a pragma. Multi-word `CC` values are partially supported but still shell-sensitive.

## Test/Build Signals
Success is exit zero with no stdout. Failures and warnings print framed diagnostics plus the Rust quick-start reference. `rust_is_available_test.py` covers missing tools, old versions, malformed output, libclang failures, version mismatch warnings, and real-tool success.
