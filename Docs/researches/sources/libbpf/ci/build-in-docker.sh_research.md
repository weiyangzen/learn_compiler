# Research: sources/libbpf/ci/build-in-docker.sh

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/ci/build-in-docker.sh`
- Purpose: bootstrap script for Ubuntu cross-arch Docker CI runs.
- Key details: enables strict bash mode, sets noninteractive apt and timezone, installs `tzdata`, `build-essential`, `sudo`, sources `${GITHUB_WORKSPACE}/ci_setup`, then runs `$CI_ROOT/managers/ubuntu.sh`.
- Dependencies/integration: used by `build.yml` non-`amd64` Ubuntu jobs; assumes the host copied `/tmp/ci_setup` into the workspace as `ci_setup`.
- Risks/study notes: file naming differs from `/tmp/ci_setup` and depends on the caller’s copy step; script mutates the container image at runtime, so CI reproducibility depends on Ubuntu package mirrors.
