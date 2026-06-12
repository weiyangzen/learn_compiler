# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/freebsd/auxvec.rs

## Purpose
This file parses FreeBSD ELF auxiliary-vector hardware capability entries using `sysctl(KERN_PROC_AUXV)` and exposes a small cached representation for feature detectors.

## Important APIs/Data Structures
- Constants `AT_HWCAP` and `AT_HWCAP2`.
- `AuxVec { hwcap, hwcap2 }`.
- `auxv() -> Result<AuxVec, ()>`.
- Private `archauxv(key) -> Result<usize, ()>`.
- Local FFI structs `Elf_Auxinfo` and `unnamed`.

## Control Flow
`auxv()` queries `archauxv` for `AT_HWCAP` and `AT_HWCAP2`, returning `AuxVec` only if both calls succeed and both values are non-zero. `archauxv` allocates a fixed-size auxv buffer, calls `libc::sysctl` with `KERN_PROC_AUXV`, then scans entries for the requested key and returns its value. If `sysctl` fails or the key is absent, it falls back to `Ok(0)`; the outer function then interprets zero values as a failure to detect capabilities.

## Dependencies
- `crate::mem` for size calculations.
- `libc` sysctl APIs and FreeBSD kernel MIB constants.

## Integration Points
FreeBSD ARM and PowerPC detectors depend on this parser, and any future FreeBSD feature backend would reuse its `AuxVec` contract.

## Risks
- The fixed array length assumes the auxv fits in 27 `Elf_Auxinfo` slots.
- Returning `Ok(0)` on lookup failure makes “missing key” and “kernel returned zero” indistinguishable, though the caller treats both as unsupported.
- The implementation is kernel-ABI-sensitive.

## Test/Build Signals
The file has no dedicated tests, but its API shape is mirrored by the Linux auxv parser, and its consumers fail closed by disabling all features when parsing does not succeed.
