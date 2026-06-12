# Research: sources/linux/arch/arm64/boot/dts/intel/Makefile

## Purpose
This Makefile declares ARM64 Intel DTB build targets for SoCFPGA and Keem Bay platforms. It is the vendor-local Kbuild manifest controlling which Intel-family DT artifacts are emitted.

## Important APIs/data structures
The file has two Kbuild assignments:

- `dtb-$(CONFIG_ARCH_INTEL_SOCFPGA) += ...` with a backslash-continued list of 10 SoCFPGA DTBs.
- `dtb-$(CONFIG_ARCH_KEEMBAY) += keembay-evm.dtb`.

The SoCFPGA list covers Agilex, Agilex3, Agilex5, N6000, modular, NAND, eMMC, and N5X variants.

## Control flow
Declarative Kbuild flow:

1. If `CONFIG_ARCH_INTEL_SOCFPGA` is enabled, the multiline list contributes the SoCFPGA DTB targets.
2. If `CONFIG_ARCH_KEEMBAY` is enabled, `keembay-evm.dtb` is added.
3. The parent DT build compiles the resulting target set.

The only logic is Kconfig-driven variable selection.

## Dependencies
- Depends on Kbuild `dtb-*` semantics.
- Depends on `CONFIG_ARCH_INTEL_SOCFPGA` and `CONFIG_ARCH_KEEMBAY`.
- Depends on the corresponding DTS files for each listed board.

## Integration points
- Consumed by the ARM64 DTS top-level Makefile chain.
- Integrates Intel board support into standard `dtbs` builds.
- Encodes a split between SoCFPGA and Keem Bay support using separate Kconfig symbols.

## Risks
- The long continued assignment can hide missing or renamed board files until build time.
- Adding a board under the wrong Kconfig gate would make it disappear from expected builds.
- There is no overlay composition or additional per-target flag logic in this file, so more complex Intel DT packaging must happen elsewhere.

## Test/build signals
- `make dtbs` with the relevant Intel Kconfig selections is the direct validation path.
- The presence of a single multiline assignment is a maintainability convenience but also a place where formatting mistakes could affect many targets.
- No file-local tests or comments beyond the SPDX header are present.
