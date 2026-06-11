# Research: sources/llvm-project/clang/test/Sema/warn-type-safety-mpi-hdf5.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-type-safety-mpi-hdf5.c`
Mocks MPI and HDF5 APIs to test `pointer_with_type_tag` / `type_tag_for_datatype` across predefined datatypes, user-defined datatypes, layout-compatible structs/unions, null-only tags, and signedness-sensitive `char` handling. It supports both OpenMPI-style pointer datatypes and MPICH-style integer datatypes via preprocessor branches. Integration role is end-to-end type-tag semantic checking against real-ish ABI conventions; risk is that these diagnostics depend on detailed attribute propagation and target `char` signedness.
