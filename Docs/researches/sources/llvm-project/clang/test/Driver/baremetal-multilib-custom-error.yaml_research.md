# Research: sources/llvm-project/clang/test/Driver/baremetal-multilib-custom-error.yaml

Source group: `group-005806-0820ce15b869`
Grouped report: `Docs/researches/groups/group-005806-0820ce15b869_research.md`

## `sources/llvm-project/clang/test/Driver/baremetal-multilib-custom-error.yaml`
- Purpose: self-contained multilib config plus driver tests for explicit error variants.
- Key coverage: `MultilibVersion`, `Variants` with `Dir` and `Error`, and a `Mappings` regex that normalizes `+mve`; `mve-softfloat` is intentionally rejected.
- Dependencies/integration: exercised through `--multi-lib-config=%s`, `-print-multi-directory`, and `-print-multi-lib`.
- Risks/study notes: regex-based flag normalization is the core behavior; small canonicalization changes can redirect or suppress the intended error path.
