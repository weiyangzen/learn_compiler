# Research: sources/libunwind/.github/workflows/CI-unix.yml

## Purpose
This GitHub Actions workflow is the main Unix CI matrix for `libunwind`. It validates autotools configure/build/test behavior across native Linux targets and cross-built QEMU-driven targets.

## Important APIs/Data Structures
- Two jobs: `build` and `build-cross-qemu`.
- Matrix axes: native `HOST` plus optimization level `OPT`; cross `config` objects with `target`, `toolchain`, `host`, and `qemu`.
- Core commands: `autoreconf -i`, `./configure`, `make`, and `make check`.

## Control Flow
- Native job installs the necessary compiler package for each host tuple, configures with `--build/--host`, then builds.
- Tests run only for `x86_64-linux-gnu` and `x86-linux-gnu`; failure paths print `tests/test-suite.log`.
- Cross job installs newer `qemu-user-static`, adds the target cross-compiler, configures with a custom `--with-testdriver`, builds, and runs `make check` under QEMU with static linkage and `QEMU_LD_PREFIX`.

## Dependencies
- Ubuntu runners, apt packages for cross toolchains, QEMU user emulation, autotools, and the repo’s `scripts/qemu-test-driver`.

## Integration Points
- Exercises the `configure.ac`/`Makefile.am` build flow directly rather than CMake.
- Provides the practical coverage signal for many architecture headers and remote-unwind code paths listed in this work item.

## Risks
- The workflow downloads QEMU from an Ubuntu archive URL, which is brittle and network-dependent.
- Native tests do not cover all built architectures; several targets only get compile/build confidence.
- Cross tests rely on static linking and emulation behavior that may diverge from real hardware.

## Test/Build Signals
- Successful `make` and `make check` are the primary signals.
- `tests/test-suite.log` emission on failure is the main diagnostic hook.
- Optimization matrix coverage (`O0`, `O3`) helps detect both debug-only and optimizer-sensitive regressions.
