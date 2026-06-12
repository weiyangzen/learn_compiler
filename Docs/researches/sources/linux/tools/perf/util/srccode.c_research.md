# Research: sources/linux/tools/perf/util/srccode.c

## Purpose

`srccode.c` caches source files and returns slices for requested source lines. It supports perf annotation and source display code that needs quick access to source text after source-line resolution has found a filename and line number.

## Important APIs and Data Structures

The public API is `find_sourceline(char *fn, unsigned line, int *lenp)`. The central private structure is `struct srcfile`, which stores the filename, mmap address, map length, line-start pointer array, line count, hash node, and LRU list node. Global state includes a fixed hash table, an LRU list, total mapped size, and cached file count.

## Control Flow

`find_sourceline()` calls `find_srcfile()`, converts the one-based line to zero-based, validates the line, and returns a pointer to the line start plus its length. `find_srcfile()` first looks in the hash table and moves hits to the LRU front. On misses it prunes old entries while cache limits are exceeded, opens and stats the file, mmaps it read-only, counts lines, builds the line-start array, and inserts the file into both the LRU list and hash bucket.

## Dependencies

The file uses Linux list and hlist helpers, zalloc helpers, `debug.h`, `hashmap.h` for `str_hash()`, `page_size` from internal lib support, and POSIX `open`, `fstat`, `mmap`, `munmap`, and `close`.

## Integration Points

This cache sits downstream of source-line lookup from `srcline.c` and upstream of UI code that prints annotated source snippets. It does not own the filename argument but owns duplicated cached filenames and mapped file memory.

## Risks

The returned line is not NUL-terminated and points into an mmap owned by the cache, so callers must use `lenp` and not retain pointers across cache eviction. The open-error path leaks an open file descriptor if `fstat()` fails after a successful `open()`. The mmap length is rounded to page size, while cache accounting uses file size. Empty files and files without a trailing newline have special line-count behavior.

## Test and Build Signals

Signals include building with mmap and Linux list support, looking up first, middle, last, out-of-range, and empty-file lines, verifying cache hit movement, eviction by file count and total size, and checking that returned lengths exclude newline characters.
