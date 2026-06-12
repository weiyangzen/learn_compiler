# Research: sources/gcc/libgrust/rustc-lib/stdarch/crates/std_detect/src/detect/os/linux/auxvec.rs

## Purpose
This parser reads Linux ELF auxiliary-vector hardware capability entries and exposes them as a small `AuxVec` struct for runtime CPU feature detection across ARM, AArch64, MIPS, and PowerPC.

## Important APIs/Data Structures
- Constants `AT_HWCAP` and target-gated `AT_HWCAP2`.
- `AuxVec { hwcap, hwcap2 }`.
- `auxv() -> Result<AuxVec, ()>`.
- Optional helpers `getauxval`, `auxv_from_file`, `auxv_from_buf`.
- Test module with live and fixture-based validation.

## Control Flow
The top-level `auxv()` chooses between multiple acquisition strategies based on cargo features. With `std_detect_dlsym_getauxval`, it first resolves `getauxval` dynamically via `dlsym`; if that fails and file I/O is enabled, it falls back to `/proc/self/auxv`. Without the dlsym feature it directly calls a linked `ffi_getauxval`. Parsed values are accepted only when the architecture-specific required keys are present and non-zero. The file path reader decodes raw bytes into a fixed `[usize; 64]` buffer and scans `(key, value)` pairs.

## Dependencies
- Optional `std` file I/O.
- Optional `libc` dynamic symbol lookup.
- `crate::mem`.
- Test-only external `auxv` crate.

## Integration Points
Linux architecture detectors all depend on this parser. Cargo features let the same crate work in `no_std`-oriented environments, dynamic-linking scenarios, and test contexts that can read procfs.

## Risks
- Behavior differs materially by cargo feature selection.
- Non-zero filtering means legitimate zero capability words are treated as failure, though that is acceptable for current targeted architectures.
- MIPS comments note `getauxval` and procfs behavior can be unreliable under qemu.

## Test/Build Signals
The test module compares results against the external `auxv` crate, dumps live auxv data, and parses bundled fixture files such as `linux-rpi3.auxv`. Feature flags `std_detect_dlsym_getauxval` and `std_detect_file_io` are explicit build signals.
