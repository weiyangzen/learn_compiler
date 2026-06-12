# Research: sources/gcc/libgrust/rustc-lib/stdarch/.github/workflows/main.yml

## Purpose
Defines the primary GitHub Actions CI pipeline for `stdarch`, orchestrating style checks, documentation generation, intrinsic verification, environment-override tests, and a broad cross-target test matrix.

## Important APIs/data structures
- Workflow triggers on pushes to `auto`/`try` and pull requests to `master`
- Jobs: `style`, `docs`, `verify`, `env_override`, `test`
- Matrix target metadata including `os`, `rustflags`, `norun`, `disable_assert_instr`, and `test_everything`
- Shell entry points: `ci/style.sh`, `ci/dox.sh`, `ci/run.sh`, `ci/run-docker.sh`

## Control flow
`style` runs first and gates the remaining jobs. `docs` builds and optionally publishes documentation to `gh-pages` on pushes to `master`. `verify` runs the `stdarch-verify` crate, and `env_override` exercises `std_detect` feature override behavior. The `test` job expands into a large target matrix: it installs nightly, adds targets where needed, sets environment variables from matrix metadata, and dispatches either directly to `ci/run.sh` or through Docker via `ci/run-docker.sh` depending on platform and target type.

## Dependencies
- GitHub Actions runners on Ubuntu, macOS, and Windows
- Rust nightly toolchain and `rustup`
- Docker for Linux-hosted emulated/containerized targets
- Repository scripts and crates such as `stdarch-verify` and `std_detect`

## Integration points
- Central integration hub for the `stdarch` workspace.
- Connects high-level CI policy to lower-level shell/Rust runner scripts and per-target environment toggles.
- Publishes generated docs for the repository.

## Risks
- Large matrix complexity increases maintenance cost and the chance of target-specific skew.
- Uses older Actions conventions like `set-env`, which are historically sensitive to platform and security model changes.
- Dynamic nightly installation means failures can come from upstream toolchain movement rather than local changes.

## Test/build signals
- Strongest automated signal for `stdarch` in this subset.
- Separates style, docs, verification, and execution paths, which helps localize failures by subsystem.
