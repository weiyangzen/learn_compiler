# Research: sources/gcc/libgrust/rustc-lib/stdarch/ci/run-docker.sh

## Purpose
Wraps `stdarch` target builds/tests in Docker, selecting the appropriate container image and passing through toolchain, target, and test-control environment variables.

## Important APIs/data structures
- Shell function `run()`
- Target normalization that strips `-emulated`
- `docker build` against `ci/docker/<target>/Dockerfile`
- `docker run` with mounted cargo home, sysroot, checkout, and writable target directory
- Forwarded env vars such as `TARGET`, `STDARCH_TEST_EVERYTHING`, `STDARCH_DISABLE_ASSERT_INSTR`, `NORUN`, `NOSTD`, `RUSTFLAGS`

## Control flow
The script either iterates over all directories in `ci/docker/*` when no argument is supplied or runs a single requested target. For each target it builds the Docker image, ensures `target/` exists, then launches the container and executes `ci/run.sh` inside it with the appropriate environment.

## Dependencies
- Requires Docker, `cargo`, `rustc`, and local access to the repository checkout.
- Depends on per-target Dockerfiles under `ci/docker/`.

## Integration points
- Used by the GitHub Actions Linux test matrix for many cross and emulated targets.
- Delegates actual Rust build/test logic to `ci/run.sh`.

## Risks
- Correctness depends on consistent Dockerfile naming and environment forwarding.
- Mounting the host cargo toolchain and sysroot into containers couples container runs to host toolchain layout.
- `--privileged` broadens execution power and can hide container-environment issues.

## Test/build signals
- Successful container build and run indicate the cross-target environment is viable.
- Separates infrastructure failures from Rust-test failures by making the container boundary explicit.
