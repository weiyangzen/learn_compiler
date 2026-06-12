# Research: sources/linux/tools/testing/selftests/memfd/fuse_test.c

## Purpose
This program tests memfd sealing interactions with get_user_pages by racing `F_ADD_SEALS(F_SEAL_WRITE)` against a delayed direct-IO read into a shared memfd mapping.

## Important APIs/Data Structures
It uses memfd helper functions, `F_GET_SEALS`, `F_ADD_SEALS`, `F_SEAL_WRITE`, shared/private `mmap()`, `clone()` with `CLONE_FILES | CLONE_FS | CLONE_VM`, and global `global_mfd`/`global_p` shared with the sealing thread.

## Control Flow
The program opens a FUSE file, creates and maps a sealable memfd, spawns a clone thread that waits 200 ms, unmaps the shared mapping, tries to add `F_SEAL_WRITE` expecting `EBUSY` or future success, waits if needed, then seals again. The main thread performs `read(fd, p, mfd_def_size)` into the mapped memfd while FUSE delays completion, then verifies final seal state and whether data was preserved or discarded consistently.

## Dependencies
It depends on the FUSE filesystem from `fuse_mnt.c`, memfd sealing support, optional hugetlbfs mode, `default_huge_page_size()`, clone, mmap, and fcntl seal operations.

## Integration Points
`run_fuse_test.sh` invokes this against `./mnt/memfd`; `run_hugetlbfs_test.sh` also runs it in hugetlbfs mode. It complements `memfd_test.c` by targeting a specific GUP/seal race.

## Risks
Timing depends on the FUSE read delay and the 200 ms sealing-thread sleep. Future kernels that solve the race by page replacement are allowed and print a success note. Hugetlbfs mode changes mapping size and write support assumptions.

## Test/Build Signals
Pass prints `fuse: DONE`. Abort messages identify unexpected seal results, read failures, EOF, or mismatched data/seal consistency.
