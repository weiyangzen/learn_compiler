# Research: sources/linux/lib/crc/riscv/crc-clmul-consts.h

## Purpose
Defines precomputed Barrett-reduction constants for RISC-V carryless-multiply CRC implementations.

## Important APIs/Data Structures
- Provides `struct crc_clmul_consts` instances for CRC16 T10DIF, CRC32 BE, CRC32 LE, CRC32C, CRC64 ECMA, and CRC64 NVMe.
- Each constant set supplies polynomial and reduction parameters consumed by the CLMUL template.

## Control Flow
The file has no executable control flow. Dispatch headers choose a constant set and pass it to the relevant `crc*_clmul()` function, whose template code uses the constants during folding and reduction.

## Dependencies
Depends on the `struct crc_clmul_consts` definition visible before inclusion through `crc-clmul.h` and its template users.

## Integration Points
Used by `riscv/crc-t10dif.h`, `riscv/crc32.h`, `riscv/crc64.h`, and the CLMUL implementation files for algorithm-specific polynomial selection.

## Risks
Constants are algorithm-critical; a single wrong value can produce deterministic but invalid CRCs. MSB-first and LSB-first constants must not be interchanged.

## Test/Build Signals
Build signal is successful compilation of all RISC-V CLMUL instantiations. Runtime signal is KUnit passing for T10DIF, CRC32 variants, and CRC64 variants on Zbc-capable RISC-V systems.
