# Research: sources/gcc/libitm/config/arm/hwcap.cc

## Purpose
Initializes the ARM hardware capability mask used by libitm assembly so transactional entry/exit code knows whether optional register files like VFP or iWMMXt must be preserved. This is a runtime hardware-discovery shim rather than a transaction algorithm.

## Important APIs/Data Structures
Defines the hidden global `int GTM_hwcap` and the constructor `init_gtm_hwcap()`. The file uses `Elf32_auxv_t` entries and the `AT_HWCAP` aux-vector key to populate the bitmask declared in `hwcap.h`.

## Control Flow
`GTM_hwcap` is seeded from compile-time feature macros and, on Linux, refined in a constructor that reads `/proc/self/auxv`, scans for `AT_HWCAP`, and replaces the default bitmask when found. Failure to open or read the aux-vector leaves the compile-time default in place.

## Dependencies
Depends on `libitm_i.h`, `hwcap.h`, and Linux interfaces such as `open`, `read`, `close`, and `<elf.h>`. `config/arm/sjlj.S` consumes `GTM_hwcap` directly to decide whether to save and restore VFP and iWMMXt state.

## Integration Points
This file is tightly integrated with the ARM assembly entry stubs and indirectly with the jump-buffer layout in `config/arm/target.h`. It is one of the few libitm target helpers that executes before any transaction begins due to the constructor attribute.

## Risks
Relying on `/proc/self/auxv` means non-Linux or restricted environments may fall back to compile-time defaults, which can be wrong for multilib combinations. Incorrect feature bits would corrupt saved context only on targets that actually use VFP or iWMMXt, making failures environment-sensitive.

## Test/Build Signals
Useful signals are ARM runtime tests that force abort/longjmp on systems with and without VFP/iWMMXt. Build failures are unlikely; runtime misbehavior around preserved FP/vector state is the main indicator.
