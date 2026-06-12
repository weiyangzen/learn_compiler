# Research: sources/linux/fs/gfs2/gfs2.h

## Purpose

`gfs2.h` is a tiny shared constants header for the GFS2 source files in this subset. It does not define locking, inode, or VFS behavior itself; instead, it provides small, widely used compile-time constants that make call sites more readable.

The header currently defines two boolean-style enum pairs for creation and force semantics, plus `GFS2_FAST_NAME_SIZE`, a small-name threshold used by other GFS2 code paths outside this file.

## Important APIs/Data Structures

- `NO_CREATE` and `CREATE`: integer constants used to tell lookup/allocation helpers whether a missing object should be created. In this subset, `gfs2_glock_get()` in `glock.c` takes a `create` argument and callers such as `gfs2_inode_lookup()`, `gfs2_create_inode()`, and `gfs2_glock_nq_num()` pass `CREATE` when they expect a glock object to be allocated if absent.
- `NO_FORCE` and `FORCE`: integer constants for force/no-force call contracts. This header only declares the values; no force-taking API is defined in this file.
- `GFS2_FAST_NAME_SIZE`: a fast-name size constant set to 8. This header does not define the storage structure that consumes it.

There are no structs, exported functions, inline helpers, or global variables in this header.

## Control Flow

There is no runtime control flow. The entire file is an include guard and constant declarations. Its practical effect occurs at compile time, where included source files receive common symbolic names instead of raw integer literals.

## Dependencies

This header has no includes and depends only on the C preprocessor and enum syntax. Its consumers in this subset include `file.c`, `glock.c`, `glops.c`, and `inode.c`, all of which include `gfs2.h` near the top before pulling in more specialized headers.

## Integration Points

- `glock.c`: `gfs2_glock_get()` interprets the `create` argument, and several paths pass `CREATE` to request glock allocation.
- `inode.c`: inode lookup and creation use `CREATE` when acquiring inode and iopen glocks.
- `file.c` and `glops.c`: include this header for shared GFS2 constants even when the direct usage is elsewhere in the compilation unit or included interfaces.

Because the constants are simple integers rather than typed enums tied to a specific API, they integrate broadly but rely on call-site discipline.

## Risks

- The generic names `CREATE`, `FORCE`, and their negative forms are short and could collide if included in a wider namespace. The include guard limits repeat inclusion but not name breadth.
- The constants do not encode type safety. Passing `FORCE` to an API expecting `CREATE`, or vice versa, is possible at compile time.
- Changes to `GFS2_FAST_NAME_SIZE` could alter structure sizing or fast-path behavior elsewhere in GFS2 even though this file gives no local context for those consequences.

## Test/Build Signals

- A successful kernel build of files including this header verifies the include guard and constant visibility.
- Compile errors around `CREATE` or `NO_CREATE` in `glock.c` or `inode.c` would be the most direct signal of a broken integration.
- There are no direct runtime tests for this header; behavior is observed through higher-level glock acquisition and inode creation paths.
