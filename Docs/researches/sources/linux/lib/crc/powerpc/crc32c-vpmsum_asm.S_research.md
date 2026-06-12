# Research: sources/linux/lib/crc/powerpc/crc32c-vpmsum_asm.S

## Purpose
Instantiates the PowerPC VPMSUM template as the CRC32C vector implementation.

## Important APIs/Data Structures
- Defines `CRC_FUNCTION_NAME` as `__crc32c_vpmsum`.
- Defines `REFLECT` before including `crc-vpmsum-template.S`, selecting reflected CRC behavior.

## Control Flow
There is no standalone algorithm outside macro setup; inclusion expands the shared template into the `__crc32c_vpmsum()` function. The generated function processes aligned vector blocks and returns an updated CRC32C value to the C dispatch layer.

## Dependencies
Depends on `crc-vpmsum-template.S`, PowerPC VMX/crypto assembler support, and caller-side SIMD gating in `powerpc/crc32.h`.

## Integration Points
Linked into the composite CRC32 object for PowerPC optimized builds and called by `crc32c_arch()` for sufficiently large aligned data.

## Risks
The `REFLECT` macro is essential for CRC32C bit ordering; removing or changing it would make the shared template compute the wrong variant. Wrapper line offsets can obscure errors that originate in the included template.

## Test/Build Signals
Build signal is successful template instantiation and symbol resolution for `__crc32c_vpmsum`. Runtime signal is CRC32C KUnit success on vector-crypto PowerPC systems.
