# Research: sources/gcc/zlib/test/infcover.c

## Purpose
This test program is a targeted coverage harness for zlib’s inflate-side implementation, intended to exercise uncommon branches, error paths, memory-failure paths, and internal helper logic. It exists specifically for code-coverage builds (`./configure --cover && make cover`) rather than normal user-facing functionality.

## Important APIs/Data Structures
The file uses public inflate APIs plus internal structures from `inflate.h` and `inftrees.h` under `#define ZLIB_INTERNAL`. Its own important data structures are `struct mem_item` and `struct mem_zone` for allocation tracking, and helper functions such as `mem_setup`, `mem_limit`, `mem_done`, `h2b`, `inf`, `cover_support`, `cover_wrap`, `cover_back`, `try`, `cover_inflate`, and `cover_trees`. It also directly invokes internal routines like `inflate_table()` and mutates `struct inflate_state` fields to force impossible states.

## Control Flow
The harness first installs tracked allocators into a `z_stream`, then drives many narrowly scoped subtests. `inf()` converts hexadecimal input to bytes, runs `inflateInit2()`, optionally captures gzip headers, incrementally feeds input, handles dictionary and copy paths, and tears the stream down. The `cover_*` functions then systematically probe initialization/version errors, wrapper/header parsing, memory exhaustion, `inflateBack()` edge cases, malformed block/data cases, and the not-enough-table-space branches in `inflate_table()`. Assertions are used aggressively, so any unexpected result aborts the run immediately.

## Dependencies
This file depends on public zlib headers plus internal headers that are not part of the stable external API. It also needs a standard C runtime with `assert`, `malloc`, `realloc`, `free`, and string/stdio helpers. Because it manipulates `struct inflate_state`, it is tightly coupled to zlib’s internal implementation layout.

## Integration Points
`infcover.c` integrates directly with zlib’s coverage-oriented build workflow and is a validation companion to `inflate.c`, `inflate.h`, `inflateBack`, and `inftrees.c`. It is unusual among tests because it intentionally reaches below the public API surface to validate internal invariants and branch coverage.

## Risks
This file is highly sensitive to internal refactors: any state-layout change, renamed mode enum, or behavior change in internal helpers can break the harness even if the public API remains correct. Because it uses asserts rather than richer diagnostics, failures are abrupt. It also intentionally triggers memory and state corruption scenarios, so it must not be mistaken for production example code.

## Test/Build Signals
The explicit build signal is the source comment `./configure --cover && make cover`. Runtime signals are stderr lines such as `inflate built-in memory routines`, `inflate bad parameters`, `inflateBack bad parameters`, and `inflate_table not enough errors`, combined with the absence of assertion failures or leaks reported by `mem_done()`.
