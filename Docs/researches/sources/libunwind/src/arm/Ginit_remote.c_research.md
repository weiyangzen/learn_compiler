# Research: sources/libunwind/src/arm/Ginit_remote.c

## Purpose
This file implements remote cursor initialization for ARM, using a caller-supplied address space and register context instead of the singleton local one.

## Important APIs/Data Structures
- `unw_init_remote(unw_cursor_t *, unw_addr_space_t, void *)` is the exported entry point.
- `common_init()` from `init.h` is reused so local and remote cursors share the same initial register-location conventions.
- `struct cursor` fields such as `as`, `as_arg`, and architecture-private state are populated here.

## Control Flow
The function clears the cursor, attaches the supplied address space and context argument, runs target initialization, and then delegates to `common_init()` so the cursor starts with consistent IP, CFA, and register-location metadata.

## Dependencies
- Depends on `init.h` and `unwind_i.h` for cursor setup primitives.
- Depends on the caller having built a compatible address space with callbacks such as those created by `Gcreate_addr_space.c`.
- Direct includes in the file: `"init.h"`, `"unwind_i.h"`.
- Locally defined functions or helpers include: `files`.

## Integration Points
- This path is the constructor counterpart to remote accessors and proc-info lookups.
- The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files.

## Risks
- Remote unwinding is only as good as the callback table supplied by the caller, so this initializer cannot guard against bad remote access semantics.
- Because it shares `common_init()` with local cursors, architecture-private assumptions must remain valid for both usage modes.
- The listed source is 45 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
The file belongs to the ARM source sets that `src/CMakeLists.txt` and `src/Makefile.am` enumerate for both the common `libunwind.la` build and the arch-specific `libunwind-arm.la` variant, with OS-specific selection in `Makefile.am` for `Gos-*` and `Los-*` files. Remote cursor setup is usually covered only in integration tests that supply a synthetic or ptrace-backed address space.
