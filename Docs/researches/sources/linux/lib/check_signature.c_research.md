# Research: sources/linux/lib/check_signature.c

## Purpose
`check_signature.c` checks whether an MMIO address contains a specified byte signature.

## Important APIs and Data Structures
- Exported API: `check_signature(const volatile void __iomem *io_addr, const unsigned char *signature, int length)`.

## Control Flow
The function loops for `length` bytes, reads each MMIO byte with `readb()`, compares it to the signature byte, and returns 0 on the first mismatch or 1 after a complete match.

## Dependencies
The file depends on `linux/io.h` for MMIO accessors and export support.

## Integration Points
Used by architecture, firmware, and device probing code that searches mapped ROM/BIOS regions for known signatures.

## Risks
- The caller must pass a valid ioremapped range covering `length` bytes.
- A negative `length` causes the loop to run until integer underflow behavior exhausts memory access; callers must validate length.
- Byte-by-byte MMIO reads can be slow or have side effects on unsuitable regions.

## Test/Build Signals
- Tests can use an emulated or test-mapped IO region with matching and nonmatching signatures.
- Static review should ensure callers never pass negative lengths or unmapped addresses.
