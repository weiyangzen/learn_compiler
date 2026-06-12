# Research: sources/linux/arch/mips/include/asm/octeon/octeon-feature.h

## Purpose
`octeon-feature.h` centralizes model-based feature detection for Octeon chips. It converts processor-family knowledge and a few fuse/runtime checks into a stable feature predicate API for higher-level code.

## Important APIs/data structures
- `enum octeon_feature` enumerates architectural capabilities such as `PKND`, `CN68XX_WQE`, `PCIE`, `SRIO`, `ILK`, `USB`, `CIU3`, `FPA3`, and more.
- `enum octeon_feature_bits` currently exposes `OCTEON_HAS_CRYPTO`.
- `__octeon_feature_bits` is an external runtime bitmask.
- `octeon_has_crypto()` is a direct bit test.
- `octeon_has_feature(enum octeon_feature feature)` is the main switch-based feature predicate.

## Control flow
- `octeon_has_feature()` is a large switch statement. Most cases are pure model tests via `OCTEON_IS_MODEL()`.
- A few cases include extra runtime logic, notably `OCTEON_FEATURE_DORM_CRYPTO`, which reads `CVMX_MIO_FUS_DAT2` and checks fuse bits.
- Unknown or unsupported cases fall through to `false`.

## Dependencies
- Includes `cvmx-mio-defs.h` and `cvmx-rnm-defs.h`.
- Depends on `OCTEON_IS_MODEL()` and model-family constants from `octeon-model.h`.
- Uses `cvmx_read_csr()` for fuse inspection.

## Integration points
- Used throughout packet, interrupt, PCIe, SRIO, and memory-management code to select correct layouts or capabilities.
- `cvmx-wqe.h` is a direct example: it uses `OCTEON_FEATURE_CN68XX_WQE` to pick the right field layout.

## Risks
- The switch is a compatibility policy table; stale entries can hide new hardware features or misclassify later revisions.
- Some predicates are family-only approximations rather than direct capability probes.
- `octeon_has_feature()` is documented as not ideal for fast paths, so overuse in hot code can add overhead.

## Test/build signals
- Header-only inline predicates; build coverage depends on the includer having model macros and fuse register unions available.
- Functional validation requires model-accurate runtime environments; none were executed here.
