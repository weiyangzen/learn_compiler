# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/clear_cache_test.c

## Purpose
This test verifies that compiler-rt's `__clear_cache` makes newly written executable memory visible to instruction fetch on native non-ARM/AArch64 targets.

## Important APIs/Data Structures
It declares `extern void __clear_cache(void *start, void *end)` and uses `typedef int (*pfunc)(void)`. `func1()` and `func2()` are static functions copied into executable memory. Helpers `memcpy_f()` and `realign_f()` account for low-bit ISA selectors on ARM and MIPS, although the lit directives exclude ARM/AArch64.

## Control Flow
`main()` allocates writable/executable memory, using split RW/RX mappings on NetBSD, `mmap` on POSIX, and `CreateFileMapping`/`MapViewOfFile` on Windows. It copies `func1`, clears the instruction cache, calls the copied function, then overwrites the buffer with `func2`, clears again, and confirms the second function executes.

## Dependencies
The file uses `<stdio.h>`, `<string.h>`, `<stdint.h>`, plus platform memory APIs from Windows headers or POSIX `unistd.h`/`sys/mman.h`.

## Integration Points
Lit requires `native-run`, excludes ARM/AArch64 targets, and requires `librt_has_clear_cache`. It links the compiler-rt builtin implementation through `%librt`.

## Risks
The test copies a fixed 128 bytes from functions, relying on the copied body being self-contained and small enough. Executable-memory policy varies by platform, and hardened systems may reject RWX mappings. It is a runtime integration test rather than a pure functional unit test.

## Test/Build Signals
Any allocation, protection, cache-clear, or execution mismatch returns `1`. Successful execution returns `0`.
