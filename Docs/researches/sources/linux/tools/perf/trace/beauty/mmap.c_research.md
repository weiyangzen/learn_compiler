# Research: sources/linux/tools/perf/trace/beauty/mmap.c

## Purpose
Formats memory-management syscall flags and advice values for `mmap`, `mremap`, and `madvise`.

## Important APIs/Data Structures
Defines `SCA_MMAP_PROT`, `SCA_MMAP_FLAGS`, `SCA_MREMAP_FLAGS`, and `SCA_MADV_BHV` around generated arrays for `PROT_*`, `MAP_*`, `MREMAP_*`, and `MADV_*`.

## Control Flow
Protection zero is rendered as `PROT_NONE`; otherwise flags go through strarray flag formatting. `MAP_ANONYMOUS` masks fd and offset arguments because the kernel ignores them. `MREMAP_FIXED` controls whether the new-address argument remains visible. `madvise` advice is a direct table lookup with fallback.

## Dependencies
Depends on generated arrays from `mmap_prot.sh`, `mmap_flags.sh`, `mremap_flags.sh`, and `madvise_behavior.sh`, plus Linux flag constants and `linux/log2.h`.

## Integration Points
Integrated through syscall argument aliases for memory syscalls in perf trace.

## Risks
Masking hidden arguments improves readability but can hide user-supplied ignored values that might matter during debugging. Header drift can make new memory flags print numerically.

## Test/Build Signals
Build signals are generated arrays compiling. Runtime signals include `PROT_READ|PROT_WRITE`, `MAP_PRIVATE|MAP_ANONYMOUS`, and hidden ignored arguments in perf trace output.
