# Research: sources/linux/drivers/net/ethernet/freescale/fman/Kconfig

## Purpose

This Kconfig file exposes Freescale/NXP DPAA Frame Manager (FMan) build options. It defines the main `FSL_FMAN` tristate for FMan support and the `DPAA_ERRATUM_A050385` boolean workaround option for an ARM64 DPAA FMan DMA erratum.

## Important APIs/data structures

- `config FSL_FMAN` is a tristate option named `"FMan support"`. It depends on `FSL_SOC || ARCH_LAYERSCAPE || COMPILE_TEST`, selects `GENERIC_ALLOCATOR`, `PHYLINK`, `PCS_LYNX`, and `CRC32`, and defaults to `n`.
- `config DPAA_ERRATUM_A050385` is a boolean option depending on `ARM64 && FSL_DPAA`, defaulting to `y`. Its help text documents a software workaround for FMan DMA transaction splitting/resource leak conditions.

## Control flow

Kconfig has no runtime control flow, but it controls build inclusion:

- Enabling `FSL_FMAN` causes the Makefile in the same directory to build FMan core, port, and MAC objects.
- Enabling `DPAA_ERRATUM_A050385` makes dependent source code compile the A050385 workaround, which aligns buffers/data starts/scatter-gather fragment lengths to avoid problematic FMan DMA splits.

## Dependencies

- `FSL_FMAN` depends on Freescale SoC, Layerscape, or compile-test coverage.
- `FSL_FMAN` selects allocator, PHY link, Lynx PCS, and CRC32 support needed by the FMan driver stack.
- The erratum option depends on ARM64 DPAA support.

## Integration points

- Integrated with `sources/linux/drivers/net/ethernet/freescale/fman/Makefile`, which uses `CONFIG_FSL_FMAN` to include `fsl_dpaa_fman.o`, `fsl_dpaa_fman_port.o`, and `fsl_dpaa_mac.o`.
- The selected PHYLINK/PCS dependencies indicate integration with modern phylink-based MAC/PCS connection handling.
- The erratum symbol is intended for DPAA datapath sources that must alter buffer alignment under affected hardware.

## Risks

- `FSL_FMAN` selects dependencies automatically; build environments that did not otherwise enable PHYLINK/PCS_LYNX/CRC32 will still compile those components.
- The erratum help text describes traffic-stalling failure modes under heavy load; disabling the workaround on affected ARM64 DPAA systems risks packet processing stalls.
- The workaround can impose alignment constraints that may affect buffer layout and performance.

## Test/build signals

- Configuration signal: `CONFIG_FSL_FMAN=m/y` should produce FMan object builds from the local Makefile.
- Compile-test signal: `COMPILE_TEST` can build FMan outside target SoCs if dependencies are satisfiable.
- Runtime validation for the erratum is stress traffic with aligned buffers and scatter-gather workloads, watching for absence of FMan packet-processing stalls.
