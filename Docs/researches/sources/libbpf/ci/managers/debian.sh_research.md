# Research: sources/libbpf/ci/managers/debian.sh

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/ci/managers/debian.sh`
- Purpose: main Debian CI manager controlling container setup, build variants, install validation, and cleanup.
- Key details: supports phases like `SETUP`, `RUN`, compiler-specific `RUN_CLANG*`/`RUN_GCC*`, and sanitizer variants; mounts repo into a Debian container, installs toolchain/deps with `aptitude`, builds `src` into `build`, verifies `build/libbpf.so` links against `libelf`, installs into `install`, and runs `test_compile.sh`.
- Dependencies/integration: invoked by the composite Debian action; sources `travis_wait.bash` though no `travis_wait` call is visible here; depends on Docker, repo layout (`./src`, `./include`, `./ci`), and runtime env like `REPO_ROOT`.
- Risks/study notes: `docker_exec` uses mutable global `ENV_VARS`, so phase ordering matters; repeated `mkdir build install` without `-p` assumes a fresh workspace/container state; link validation only checks for `libelf`, not broader ABI correctness.
