# Research: sources/linux/arch/m68k/coldfire/head.S

## Purpose
This is the earliest ColdFire startup assembly. It establishes MBAR/VBR state, discovers RAM size, initializes cache and optionally MMU state, records memory boundaries, and prepares the machine for C-level kernel entry.

## Important APIs/Data Structures
- `GET_MEM_SIZE` macro family: SoC-specific RAM sizing logic chosen at compile time.
- Data symbols `_rambase`, `_ramvec`, `_ramstart`, `_ramend`, and optional `_init_sp`: early boot state passed forward after BSS clearing.
- `_start`: common ColdFire reset entry point.
- `PLATFORM_SETUP`: optional board hook macro executed before generic memory setup.
- Cache and MMU constants such as `CACHE_INIT`, `CACHE_MODE`, `ACR*_MODE`, and `MMUBASE`: supplied by architecture headers.

## Control Flow
Execution starts at `_start`. The code disables interrupts, disables cache, optionally stores the initial stack pointer, programs MBAR, runs any platform-specific early hook, sets `VBR` to `CONFIG_VECTORBASE`, records RAM base, expands `GET_MEM_SIZE` to compute memory size, and stores `_ramend`. It then programs cache address-control registers and reenables cache. On MMU builds it additionally enables MMU registers and begins identity-mapping setup before later C startup code continues.

## Dependencies
The file depends on a large set of compile-time architecture macros from ColdFire and board headers, especially RAM sizing registers, cache layout constants, and optional MMU support. It also depends on linker placement through `__HEAD`.

## Integration Points
Every ColdFire kernel starts here before `start_kernel()`. Board headers can inject `PLATFORM_SETUP`, and later trap/interrupt code depends on `_ramvec` and the configured vector base established here.

## Risks
This file hard-codes extremely early hardware assumptions. A wrong `GET_MEM_SIZE` branch or stale register definition can mis-size RAM before the allocator exists. Because it runs before normal diagnostics, failures here are usually silent hangs or immediate crashes.

## Test/Build Signals
- Built into every ColdFire kernel image.
- Runtime validation is simply successful early boot, correct RAM sizing, and stable transition into the rest of the kernel.
- There are no tests; regressions show up as boot failures, wrong memory maps, or cache/MMU instability.
