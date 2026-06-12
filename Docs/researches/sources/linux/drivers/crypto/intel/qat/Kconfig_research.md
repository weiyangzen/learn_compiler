# Research: sources/linux/drivers/crypto/intel/qat/Kconfig

## Purpose
This Kconfig file defines the configuration matrix for Intel QuickAssist Technology drivers. It provides a hidden common symbol for shared dependencies and visible per-generation/per-virtual-function toggles, including the `420XX` family in this subset.

## Important APIs/Data Structures
- `CRYPTO_DEV_QAT` is the common tristate selected by specific device families; it in turn selects a large set of crypto/compression primitives, firmware loading, and CRC support.
- Family symbols such as `CRYPTO_DEV_QAT_420XX` gate PCI support for a particular hardware generation.
- `CRYPTO_DEV_QAT_ERROR_INJECTION` adds a debugfs-oriented heartbeat fault-injection path for testing.

## Control Flow
- Users normally select a concrete family option like `CRYPTO_DEV_QAT_420XX`, which then selects the common `CRYPTO_DEV_QAT` umbrella.
- The umbrella symbol enables the shared `qat_common/` code via the sibling Makefile, while the family symbol enables its hardware-specific subdirectory.

## Dependencies
- Most families depend on `PCI` and little-endian operation, with `COMPILE_TEST` broadening build coverage.
- VF drivers additionally select `PCI_IOV`.
- The common symbol selects Crypto API, compression, firmware, and checksum infrastructure required by QAT services.

## Integration Points
- This file is the front door for the whole `drivers/crypto/intel/qat` tree.
- Service support named here aligns with the capability and firmware selection logic implemented in family-specific files like `adf_420xx_hw_data.c`.

## Risks
- The dependency tree is wide: enabling a family pulls in many subsystems, which can mask minimal-build regressions.
- Since the common symbol is hidden and selected transitively, debugging why `qat_common` built often requires tracing family selections.

## Test/Build Signals
- Enabling `CRYPTO_DEV_QAT_420XX` should build both shared `qat_common` code and the `qat_420xx` family objects.
- Debugfs-only error injection should appear only when `CRYPTO_DEV_QAT_ERROR_INJECTION` and `DEBUG_FS` are both enabled.
- Runtime validation is PCI probe plus successful firmware discovery for the selected QAT family.
