# Research: sources/gcc/libgo/runtime/runtime_c.c

## Purpose
This file supplies low-level C implementations of runtime helpers that are easier or only possible to express in C: numeric parsing, CPU feature probing, direct file-descriptor I/O wrappers, memory-segment boundary discovery, alt-signal-stack setup, and publication barriers.

## Important APIs/data structures
- `runtime_atoi`: simple decimal parser for byte slices.
- Random/cycle state: `setRandomNumber`, `runtime_cputicks`, static `randomNumber`.
- Signal stack setup: `runtime_signalstack`.
- Raw I/O wrappers exported to Go: `runtime.open`, `runtime.read`, `runtime.write1`, `runtime.closefd`, `runtime.errno`.
- Segment helpers: `getEnd`, `getText`, `getEtext`, `getBSS`.
- CPU init and memory ordering: `runtime_cpuinit`, `publicationBarrier`.
- Linux-only `sbrk0`.

## Control flow
`runtime_cputicks` is the most target-dependent path: x86 uses `rdtsc` with `lfence`/`mfence` if SSE2 is available, s390 uses the store-clock-fast instruction, and other targets approximate ticks with `runtime_nanotime1() + randomNumber`. `runtime_cpuinit` probes CPUID for Intel vendor/SSE2 support and optionally enables AES support via `setSupportAES(true)`.

The file’s I/O wrappers mainly call the underlying syscalls and convert negative libc results into negative `errno` values where needed (`go_read`, `go_write1`). Segment helper functions query weak linker symbols or fallback addresses so the runtime can identify text, data, and BSS boundaries. `publicationBarrier` is a release fence for publication ordering.

## Dependencies
- `runtime.h`, `arch.h`, `array.h`, `config.h`.
- Platform intrinsics like `<cpuid.h>`, `__builtin_ia32_rdtsc`, and Linux `syscall`.
- Weak linker symbols such as `__go_end`, `__etext`, `__data_start`, `__edata`, `__bss_start`.

## Integration points
- Used during runtime startup, signal-stack setup, memory layout discovery, and low-level I/O/error handling.
- Supports higher-level Go runtime code that expects these helpers as exported `runtime.*` symbols.

## Risks
- CPU feature detection is architecture-specific and assumes specific vendor behavior for serialization decisions.
- Segment-boundary helpers depend on linker symbols that vary by platform and toolchain.
- `runtime_signalstack` aborts on `sigaltstack` failure, so misconfigured environments fail hard.

## Test/build signals
- Strongly gated by target macros such as `__i386__`, `__x86_64__`, `__s390__`, `__linux__`, and `HAVE_AS_X86_AES`.
- Practical validation comes from runtime startup, profiling, and syscall behavior rather than dedicated local tests.
