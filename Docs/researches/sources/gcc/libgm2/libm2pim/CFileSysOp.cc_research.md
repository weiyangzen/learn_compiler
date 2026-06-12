# Research: sources/gcc/libgm2/libm2pim/CFileSysOp.cc

## Purpose
This C++ bridge implements a subset of filesystem operations for the PIM-style Modula-2 runtime. It wraps unlink/access/stat functionality in exported C symbols that generated Modula-2 code can call portably, while hiding platform feature checks behind `config.h`.

## Important APIs/data structures
- Exported functions: `m2pim_CFileSysOp_Unlink`, `Access`, `Exists`, `IsDir`, `IsFile`.
- Native APIs: `unlink`, `access`, `stat`.
- Status convention: `A_FAIL` bitmask constant `(1<<5)` returned when `access` fails or is unavailable.
- Runtime hooks: `m2pim_M2_CFileSysOp_init/fini/dep/ctor`.

## Control flow
Each wrapper is a thin feature-gated call into libc. `Unlink` returns `unlink(filename)` when supported and `-1` otherwise. `Access` calls `access(pathname, mode)` and converts a `-1` result into the synthetic `A_FAIL` constant rather than passing the raw errno-bearing return code through. `Exists` checks `F_OK`. `IsDir` and `IsFile` call `stat`, then inspect `st_mode & S_IFMT` against `S_IFDIR` or `S_IFREG`. The constructor registers the module with the PIM runtime.

## Dependencies
- `config.h` feature macros.
- `m2rts.h` for runtime registration.
- POSIX headers: `unistd.h`, `sys/stat.h`, `fcntl.h`, and related base headers.

## Integration points
- Built into `libm2pim` as the native implementation behind `CFileSysOp.def`.
- Uses `m2pim_M2RTS_RegisterModule`, aligning with the same runtime module-registration scheme seen in other native bridges.
- Likely consumed by higher-level Modula-2 filesystem abstractions such as `FileSysOp` and `StringFileSysOp` listed in the PIM makefile.

## Risks
- `Access` overloads failure into `A_FAIL`, so callers must separately inspect `errno` to recover details; forgetting that loses information.
- `stat`-based type checks follow symlinks; if the Modula-2 semantics expect `lstat`-style behavior, this implementation differs.
- Availability stubs quietly return false or failure values on unsupported systems, which can hide configuration problems.
- The constructor registers `"CfileSysOp"` with a lowercase `f`, while the filename/module stem is `CFileSysOp`; naming mismatches are worth checking on the Modula-2 side.

## Test/build signals
- Build success depends on the expected POSIX feature macros being set in `config.h`.
- Runtime tests should cover access failure semantics, file-vs-directory classification, and unlink behavior.
- Integration tests should verify the registered module name matches what the runtime expects.
