# Research: sources/linux/fs/iomap/Makefile

## Purpose
This Kbuild file defines the iomap library composite object and conditionally includes block and swap support files.

## Important APIs/Data Structures
It adds `iomap.o` when `CONFIG_FS_IOMAP` is enabled. Core objects are `trace.o`, `iter.o`, and `buffered-io.o`; block-enabled additions are `direct-io.o`, `ioend.o`, `fiemap.o`, `seek.o`, and `bio.o`; swap support adds `swapfile.o`. It also sets `ccflags-y += -I $(src)` for local trace event includes.

## Control Flow
Kbuild always links the core iomap implementation into `iomap.o` under `CONFIG_FS_IOMAP`. If `CONFIG_BLOCK` is enabled, direct I/O, ioend, fiemap, seek, and bio-backed read/write support are linked in. If `CONFIG_SWAP` is enabled, swapfile support joins the same composite object.

## Dependencies
The file depends on Kbuild conditional object syntax and configuration symbols `CONFIG_FS_IOMAP`, `CONFIG_BLOCK`, and `CONFIG_SWAP`. The include path is needed so trace event headers can be found during compilation.

## Integration Points
This file connects filesystems selecting iomap to the shared iomap library implementation. The object composition determines whether exported helpers for block-backed I/O, fiemap/seek, and swapfile activation are available in the build.

## Risks
Omitting `bio.o` or other block-only objects under `CONFIG_BLOCK` would break callers that use bio-backed iomap helpers. Moving trace headers without adjusting `ccflags-y` can break tracepoint generation. Adding a new iomap source file requires updating the appropriate `iomap-y` or conditional list.

## Test/Build Signals
Build signals include successful `iomap.o` linkage across `CONFIG_FS_IOMAP=y/m`, block-disabled builds excluding block-specific sources, and swap-disabled builds excluding `swapfile.o`. Trace event compilation should succeed with the local include path.
