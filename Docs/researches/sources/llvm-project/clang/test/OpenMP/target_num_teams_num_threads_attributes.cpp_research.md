# Research: sources/llvm-project/clang/test/OpenMP/target_num_teams_num_threads_attributes.cpp

Source group: `group-005929-82f23b7ed465`
Grouped report: `Docs/researches/groups/group-005929-82f23b7ed465_research.md`

## `sources/llvm-project/clang/test/OpenMP/target_num_teams_num_threads_attributes.cpp`
Purpose: device-side IR attribute test for `num_teams`, `thread_limit`, and `num_threads` propagation on target kernels.

- Key setup: compiles host bitcode first, then device IR for `amdgcn`, `nvptx64`, and `spirv64`; repeated runs with explicit GPUs (`gfx900`, `sm_80`) ensure backend choice does not affect emitted OpenMP function attributes.
- Important symbols: `default_val_num_teams`, `foo1`..`foo3`, `bar1`..`bar3`, `const_int`, `thread_limit`, `num_threads`, `threads_and_teams`.
- Checks assert emitted IR function attributes such as `"omp_target_num_teams"="1"`, `"22"`, `"33"`, `"44"` and `"omp_target_thread_limit"="22"` / `"11"`.
- Semantics:
  - plain `target simd` gets default num-teams attribute `1`;
  - explicit `num_teams(...)` on `target teams` variants is preserved;
  - `num_threads(11)` on `target teams distribute parallel for thread_limit(22) num_threads(11)` yields thread-limit attribute `11`, implying parallel `num_threads` governs kernel thread limit more directly than outer `thread_limit`;
  - combined teams/thread attributes must coexist when both are relevant.
- Dependencies: host/device OpenMP linking flow, clause lowering to kernel attributes, backend-independent IR attribute emission.
- Integration role: protects ABI/performance-relevant metadata consumed by device runtime/backends rather than host-side map descriptors.
- Risks/study notes: small but important when changing team/thread selection rules or attribute naming; cross-target coverage makes it a good canary for target-specific divergence.
