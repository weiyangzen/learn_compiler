# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/dox.sh

## Purpose
Builds target-specific documentation for `core_arch` and `std_detect` across a curated set of architectures, storing the results under `target/doc`.

## Important APIs/data structures
- Shell function `dox arch target`
- Environment flags `RUSTFLAGS=--cfg core_arch_docs` and `RUSTDOCFLAGS=--cfg core_arch_docs`
- `cargo build` for `crates/core_arch` and `crates/std_detect`
- Direct `rustdoc` invocation with target-specific library paths and externs

## Control flow
The script clears `target/doc`, defines `dox`, and calls it for several architecture/target pairs. Inside `dox`, it optionally installs the target via rustup in CI, rebuilds the relevant crates for that target, then runs `rustdoc` twice to emit documentation into `target/doc/<arch>`.

## Dependencies
- Requires nightly Rust, `rustup`, `cargo`, and `rustdoc`.
- Depends on built artifacts in `target/<target>/debug/deps` for `cfg_if` and `libc`.

## Integration points
- Invoked from the GitHub Actions `docs` job.
- Feeds the generated documentation published to `gh-pages`.

## Risks
- Hard-coded extern lookups via `ls` assume a single matching compiled artifact.
- The architecture list is manually maintained.
- Direct `rustdoc` invocation is more fragile than plain `cargo doc`.

## Test/build signals
- Successful execution signals docs can be built for multiple targets, not just the host.
- Failures often reveal target-specific docs cfg issues or missing dependencies.
