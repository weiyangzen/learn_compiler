# Research: sources/libbpf/.github/actions/debian/action.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/actions/debian/action.yml`
- Purpose: composite GitHub Action that runs the Debian CI manager for a requested phase/target.
- Key details: expects `target` input; sources `/tmp/ci_setup`; invokes `ci/managers/debian.sh` in fixed order `SETUP`, requested target, then `CLEANUP`.
- Dependencies/integration: depends on the setup action having created `/tmp/ci_setup` and exported `CI_ROOT`; this is the reusable entrypoint for the Debian matrix in `build.yml`.
- Risks/study notes: cleanup is not guarded with `if: always()`, so an earlier failure can skip container teardown; behavior is delegated almost entirely to `debian.sh`.
