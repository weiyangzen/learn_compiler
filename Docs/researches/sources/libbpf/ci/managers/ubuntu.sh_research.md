# Research: sources/libbpf/ci/managers/ubuntu.sh

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/ci/managers/ubuntu.sh`
- Purpose: native Ubuntu CI manager for sanitizer-enabled build/install/link validation.
- Key details: strict bash with command tracing; installs `pkg-config`; sets `EXTRA_CFLAGS`/`EXTRA_LDFLAGS` to `-Werror -Wall -fsanitize=address,undefined`; builds `src` into `build`, checks `ldd build/libbpf.so` for `libelf`, installs into `install`, and runs `test_compile.sh`.
- Dependencies/integration: executed directly for native `amd64` builds and from `build-in-docker.sh` inside Ubuntu containers; sources `travis_wait.bash` but does not visibly call it.
- Risks/study notes: hard-fails warnings due to `-Werror`; no architecture branching inside the script, so portability relies on the surrounding container/QEMU setup.
