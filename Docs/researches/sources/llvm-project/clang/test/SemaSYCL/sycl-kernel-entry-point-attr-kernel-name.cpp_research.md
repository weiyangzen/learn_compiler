# Research: sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name.cpp

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaSYCL/sycl-kernel-entry-point-attr-kernel-name.cpp`
Purpose: semantic checks for what counts as a valid SYCL kernel name type and how names merge/conflict across declarations. Important symbols: `S1`, unions/enums `U7/E8/E9`, local/member-type cases `B10/B11`, conflicting declarations `bad13`..`bad16`, template/friend cases `B17`..`B19`. Dependencies: host/device SYCL C++17/20. Integration role: enforces “non-union class type”, forward-declarability expectations, redeclaration consistency, and global uniqueness of kernel-name arguments. Risks: several `FIXME-expected-error` comments show unresolved policy around forward-declarable local/member/dependent types. Study notes: pair this with the grammar file: grammar says “must parse as a type”; this file says “must be the right kind of type and stay consistent”.
