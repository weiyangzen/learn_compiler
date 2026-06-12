# Research: sources/linux/drivers/clk/mvebu/Kconfig

## Purpose
- Declares the internal and SoC-facing Kconfig symbols for the MVEBU clock subsystem.

## Important APIs/Data Structures
- Internal symbols: `MVEBU_CLK_COMMON`, `MVEBU_CLK_CPU`, `MVEBU_CLK_COREDIV`, and `ARMADA_AP_CP_HELPER`.
- SoC symbols: `ARMADA_370_CLK`, `ARMADA_375_CLK`, `ARMADA_38X_CLK`, `ARMADA_39X_CLK`, `ARMADA_37XX_CLK`, `ARMADA_XP_CLK`, `ARMADA_AP806_SYSCON`, `ARMADA_AP_CPU_CLK`, `ARMADA_CP110_SYSCON`, `DOVE_CLK`, `KIRKWOOD_CLK`, and `ORION_CLK`.

## Control Flow
- Build-time only: selecting SoC symbols pulls in shared helper symbols and controls which source files are compiled.

## Dependencies
- Uses Kconfig `select` relations to compose reusable helper layers under SoC-specific features.

## Integration Points
- Consumed by the sibling `Makefile` and by platform Kconfig menus elsewhere in the kernel.

## Risks
- Several helper symbols are invisible bools, so debugging why an object is or is not built requires following `select` chains.

## Test/Build Signals
- Build signal: the file cleanly separates helper layers from SoC frontends, which supports incremental compile-test coverage.
