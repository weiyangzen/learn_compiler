# Research: sources/llvm-project/compiler-rt/lib/dfsan/libc_ubuntu1404_abilist.txt

## Purpose
This file is a generated-style DFSan ABI list for the libc/libgcc surface associated with an Ubuntu 14.04-era runtime. It marks 3,439 function symbols as `uninstrumented` so DFSan's instrumentation pass treats calls into the system C library, math library, pthreads, resolver, RPC/NIS, dynamic loader, and compiler runtime support as external code without DFSan instrumentation.

## Important APIs/Data Structures
The file is data rather than executable code. Its only record shape is `fun:<symbol>=uninstrumented`, where `<symbol>` may name public APIs such as `fopen`, internal glibc entry points such as `_IO_file_xsputn`, math functions such as `floorl`, RPC/XDR helpers, or newer compatibility names such as `__isoc23_strtol`.

## Control Flow
There is no local control flow. During a DFSan-enabled compile, LLVM's sanitizer special-case-list/ABI-list reader consumes the records and applies the `uninstrumented` category to matching function names.

## Dependencies
The list depends on the exact exported symbol set of the target runtime libraries used to generate it. The companion `build-libc-list.py` script explains the intended source: `readelf -s -W` over dynamic libraries and nonshared archives for libc, libgcc, pthreads, math, dl, rt, resolver, and related Ubuntu paths.

## Integration Points
The file integrates with DFSan instrumentation configuration, alongside other DFSan ABI lists such as `done_abilist.txt`. It lets instrumented user code call uninstrumented libc routines while preserving DFSan's ABI expectations around labels and wrappers.

## Risks
The biggest risk is drift from the host libc: missing symbols may be treated as instrumented or require custom wrappers, while stale symbols are harmless but noisy. The Ubuntu 14.04 focus means this list may not match modern distributions, alternate architectures, musl, or static library variants. Because every record is uninstrumented, adding a function that should propagate labels through a custom wrapper would lose data-flow precision.

## Test/Build Signals
Useful signals are DFSan builds that do not complain about unlisted libc calls, stable ABI-list parsing, and DFSan tests showing expected taint propagation across custom-wrapped functions while ordinary libc calls remain callable. Regeneration with `build-libc-list.py` should produce the same record format, and review should focus on symbol additions/removals rather than ordering alone.
