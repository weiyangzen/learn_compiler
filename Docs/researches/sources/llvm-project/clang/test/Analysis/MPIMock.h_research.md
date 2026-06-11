# Research: sources/llvm-project/clang/test/Analysis/MPIMock.h

Source group: `group-005035-233998162bcf`
Grouped report: `Docs/researches/groups/group-005035-233998162bcf_research.md`

## `sources/llvm-project/clang/test/Analysis/MPIMock.h`
MPI mock header for analyzer tests. It defines integer stand-ins for MPI types/constants and declares common communication functions like `MPI_Isend`, `MPI_Irecv`, `MPI_Wait`, `MPI_Reduce`, plus a `std::complex` stub. Integration role is to let MPI checker tests compile and inspect request/buffer modeling without real MPI headers.
