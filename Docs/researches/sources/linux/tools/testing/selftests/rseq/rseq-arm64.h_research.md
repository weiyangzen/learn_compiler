# Research: sources/linux/tools/testing/selftests/rseq/rseq-arm64.h

## Purpose
This AArch64 header defines the rseq signature, barriers, and operation macros for 64-bit ARM, then expands the templated primitive implementation in `rseq-arm64-bits.h`.

## Important APIs/Data Structures
It defines `RSEQ_SIG_CODE`, `RSEQ_SIG_DATA`, `RSEQ_SIG`, `dmb`-based barriers, acquire/release loads and stores, table/abort macros, comparison macros, register-load/store helpers, and a byte-copy macro for memcpy-style primitives.

## Control Flow
Compile-time logic handles the signature's code/data endianness issue. The header then includes the bits file under CPU-ID, MM-CID, and CPU-ID-independent template configurations.

## Dependencies
It depends on AArch64 assembler support for `.inst`, `dmb`, load/store acquire/release instructions, and the common rseq template machinery.

## Integration Points
`rseq.h` selects this header on AArch64. The resulting primitives are linked into tests that use per-CPU operations and memcpy buffer operations.

## Risks
The signature must be encoded correctly for little-endian code and potential big-endian data. Barrier and release-store choices directly affect correctness of release-mode primitives.

## Test/Build Signals
AArch64 builds validate macro and assembler compatibility. Runtime signal is passing rseq stress tests, especially release-mode buffer and memcpy paths.
