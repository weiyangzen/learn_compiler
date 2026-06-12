# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/style.sh

## Purpose
Performs repository style checks for Rust formatting and shell-script linting.

## Important APIs/data structures
- `rustup component add rustfmt-preview`
- `cargo fmt --all -- --check`
- `shellcheck -e SC2103 ci/*.sh`
- Optional, commented-out `clippy` section

## Control flow
The script enables `set -ex`, tries to install `rustfmt-preview`, runs formatting checks if successful, then runs `shellcheck` if available; otherwise it exits with failure. The `clippy` block is currently disabled by comments.

## Dependencies
- Requires `rustup`, `cargo fmt`, and `shellcheck`.
- Depends on shell scripts living under `ci/*.sh`.

## Integration points
- Invoked by the top-level CI `style` job.
- Gates later CI jobs by catching formatting and shell-style issues early.

## Risks
- Uses preview component naming (`rustfmt-preview`), reflecting older toolchain conventions.
- `shellcheck` availability is mandatory; missing tooling fails the style job.
- Rust linting beyond formatting is intentionally disabled, reducing static-analysis coverage.

## Test/build signals
- Provides a fast preflight signal before longer build/test jobs.
- Failures are usually deterministic and easy to remediate.
