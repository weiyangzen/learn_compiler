# Research: sources/libbpf/.github/workflows/codeql.yml

Source group: `group-004751-6ebe846682a9`
Grouped report: `Docs/researches/groups/group-004751-6ebe846682a9_research.md`

## `sources/libbpf/.github/workflows/codeql.yml`
- Purpose: static analysis workflow using GitHub CodeQL for C/C++ and Python.
- Key details: runs on `master` push/PR; matrix languages are `cpp` and `python`; initializes extended security queries, runs local setup, then builds with `make -C ./src`.
- Dependencies/integration: depends on successful compilation for CodeQL database extraction; reuses local setup action to install build prerequisites.
- Risks/study notes: the Python pass likely analyzes only repository scripts visible to CodeQL, while build step is C-centric; CodeQL action is pinned to `v2`, not a full SHA.
