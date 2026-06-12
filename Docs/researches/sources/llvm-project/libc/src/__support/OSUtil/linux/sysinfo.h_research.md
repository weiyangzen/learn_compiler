# Research: sources/llvm-project/libc/src/__support/OSUtil/linux/sysinfo.h

## Purpose
This header implements Linux CPU-count discovery helpers used by libc support code. It parses sysfs CPU-list files and falls back to sched_getaffinity when parsing fails.

## Important APIs/Data Structures
Important APIs/data structures are `sysinfo::ProcParser`, `parse_nproc_from`, `parse_nproc_with_fallback_from`, `POSSIBLE_NPROC_PATH`, and `ONLINE_NPROC_PATH`. `ProcParserState` tracks CPU-list grammar parsing.

## Control Flow
Control flow opens a sysfs path, reads chunks into a fixed buffer, consumes digits/ranges/separators, counts CPUs, closes the descriptor in the destructor, and on failure counts set bits in an affinity mask returned by `sched_getaffinity`.

## Dependencies
Dependencies are visible through includes: proxy/public ABI headers "hdr/errno_macros.h"; libc support headers "src/__support/CPP/array.h", "src/__support/CPP/bit.h", "src/__support/CPP/optional.h", "src/__support/OSUtil/linux/syscall_wrappers/close.h", "src/__support/OSUtil/linux/syscall_wrappers/open.h" ....

## Integration Points
Integration point is Linux runtime support that needs processor counts without pulling in broader filesystem or stdio machinery.

## Risks
Risks: CPU-list parsing must handle numbers split across reads; malformed sysfs content should fall back cleanly; fixed 128-byte buffers and affinity masks may undercount unusually large CPU sets.

## Test/Build Signals
Build signal is successful inclusion in the relevant support target and focused unit coverage of the public helpers exposed by the header.
