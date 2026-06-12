# Research: sources/linux/lib/zlib_inflate/infutil.h

## Purpose
`infutil.h` defines the private inflate workspace layout used by the Linux kernel's preallocated zlib decompressor.

## Important APIs/Data Structures
- `struct inflate_workspace` contains `struct inflate_state` plus the sliding `working_window`.
- With `CONFIG_ZLIB_DFLTCC`, it also contains `struct dfltcc_state` and overallocates the window by `PAGE_SIZE` for page alignment.
- `WS(strm)` casts `strm->workspace` to `struct inflate_workspace *`.

## Control Flow
There is no runtime control flow in the header. `inflate.c` uses `WS(strm)` during initialization to locate persistent state and assign the window pointer.

## Dependencies
It includes `<linux/zlib.h>`. With DFLTCC it includes `../zlib_dfltcc/dfltcc.h` and `<asm/page.h>` for hardware state and alignment sizing.

## Integration Points
`zlib_inflate_workspacesize()` returns `sizeof(struct inflate_workspace)`, and callers must allocate that much memory before initialization. DFLTCC code depends on the `dfltcc_state` alignment assertion and on `GET_DFLTCC_STATE()` matching this layout.

## Risks
Changing workspace layout affects all callers that allocate by size and all code that assumes state/window placement. DFLTCC requires doubleword-aligned state and page-aligned windows; violating those constraints can break hardware calls.

## Test/Build Signals
Build-time static assertion validates DFLTCC alignment. Runtime inflate with and without DFLTCC validates that window assignment and workspace sizing are correct.
