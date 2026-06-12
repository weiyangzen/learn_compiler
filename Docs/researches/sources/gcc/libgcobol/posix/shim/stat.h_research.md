# Research: sources/gcc/libgcobol/posix/shim/stat.h

## Purpose
`stat.h` defines the fixed-width C-side ABI that `libgcobol` uses to exchange POSIX file metadata and open-flag constants with COBOL code. It intentionally avoids exposing host-native typedef widths directly.

## Important APIs/data structures
- Namespace `cbl` typedefs map `blkcnt_t`, `blksize_t`, `dev_t`, `gid_t`, `ino_t`, `mode_t`, `nlink_t`, `off_t`, `time_t`, and `uid_t` to `uint64_t`.
- `struct posix_stat_t` stores the selected `stat(2)` fields in a deterministic order:
  - device/inode/mode/link/uid/gid/rdev/size/blocksize/blocks/atime/mtime/ctime.
- `enum flags_t` defines COBOL-side `PSX_O_*` open flags.
- `enum open_mode_t` defines COBOL-side `PSX_S_*` permission and sticky/setid bits.

## Control flow
This header is declarative only. Control flow occurs in consumers like `open.cc` and `stat.cc`, which interpret the enums and populate `posix_stat_t`.

## Dependencies
- Only `<cstdint>` is included directly.
- Comments note the struct must match a COBOL copybook under `libgcobol/posix/cpy/statbuf.cpy`.

## Integration points
- Shared by `sources/gcc/libgcobol/posix/shim/open.cc` and `sources/gcc/libgcobol/posix/shim/stat.cc`.
- Intended to match COBOL definitions used by `posix-stat.cbl` and related UDFs.
- Encodes a library-controlled flag namespace distinct from host libc macros.

## Risks
- The file hardcodes Linux-like numeric values for many flags; portability to other Unix variants is not automatic.
- `uint64_t` widths simplify layout matching but may obscure signedness or semantic differences from native POSIX typedefs.
- `PSX_O_TMPFILE` is defined in terms of `PSX_O_DIRECTORY`, so both numeric stability and translation logic must remain aligned.

## Test/build signals
- Layout verification in `stat.cc` is the runtime signal that this header still matches COBOL expectations.
- Build/test coverage should include both metadata marshalling and flag translation.
- Host-type inspection tools like `sizeofs.c` help sanity-check portability assumptions but do not replace full integration tests.
