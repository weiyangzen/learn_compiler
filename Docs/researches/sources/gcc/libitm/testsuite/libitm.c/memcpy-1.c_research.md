# Research: sources/gcc/libitm/testsuite/libitm.c/memcpy-1.c

## Purpose
Stress-tests transactional `memcpy` across many alignments, lengths, and page-edge conditions.

## Important APIs/Data Structures
Uses `_ITM_beginTransaction`, `_ITM_commitTransaction`, `_ITM_memcpyRtWt`, `mmap`, `mprotect`, random fill patterns, and guard pages around source and destination buffers.

## Control Flow
`do_test` seeds buffers, runs one transactional memcpy, checks copied bytes, and scans guard regions for corruption. `main` maps guarded buffers and iterates over power-of-two, small, and irregular lengths/alignment combinations.

## Dependencies
Depends on the ABI declared in `libitm.h`, OS virtual memory calls, and backend `memtransfer` implementations generated through `dispatch.h`.

## Integration Points
Targets runtime implementations in `method-gl.cc`, `method-ml.cc`, or serial backends, depending on active dispatch.

## Risks
This focuses on functional correctness and nearby memory safety, not rollback-on-abort for memcpy.

## Test/Build Signals
Strong direct signal for transactional bulk-copy correctness, boundary handling, and absence of buffer overrun side effects.
