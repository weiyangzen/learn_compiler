# Research: sources/linux/arch/arm64/include/uapi/asm/hwcap.h

## Purpose
- Defines the public ARM64 hardware capability bit assignments exported through `AT_HWCAP`, `AT_HWCAP2`, and `AT_HWCAP3`.

## Important APIs/data structures
- Large constant sets beginning with `HWCAP_*`, `HWCAP2_*`, and `HWCAP3_*` describe architectural ISA and feature availability seen by user space.
- The file documents reserved bit ranges, including high bits intentionally left to libc.

## Control flow
- There is no local runtime flow; the kernel sets auxv bitmaps elsewhere and user-space feature dispatch reads these symbolic assignments.

## Dependencies
- Self-contained UAPI, but tightly coupled to cpufeature detection and auxv population elsewhere in the architecture.

## Integration points
- Critical ABI surface for libc ifunc dispatch, JITs, crypto libraries, and runtime ISA probing.

## Risks
- Bit reuse or renumbering is ABI breaking because applications persist feature masks and compare raw values.
- The file already spans multiple auxv words, so future additions must respect the reserved namespace rules noted in comments.

## Test/build signals
- User-space feature detection and auxv tests are the primary validation path.
