# Research: sources/linux/drivers/soc/canaan/k210-sysctl.c

## Purpose
Implements the Kendryte K210 system controller platform driver and very early SoC clock initialization needed before all SRAM can be used.

## Important APIs/Data Structures
`k210_sysctl_probe()` obtains and enables the sysctl bus clock, then calls `devm_of_platform_populate()`. `k210_soc_early_init()` maps the fixed sysctl base and calls `k210_clk_early_init()`. The OF match targets `canaan,k210-sysctl`.

## Control Flow
At early SoC init, `SOC_EARLY_INIT_DECLARE()` invokes the fixed-address mapping and clock early-init path for `canaan,kendryte-k210`. Later, the built-in platform driver probes the sysctl device, enables its clock, and creates child platform devices.

## Dependencies
Depends on the K210 clock provider, OF platform population, and the RISC-V `SOC_EARLY_INIT_DECLARE()` mechanism.

## Integration Points
Provides the parent sysctl device for child devices under the DT node and hands the MMIO base to early clock code before normal platform probing.

## Risks
The early path uses a hard-coded physical base/size and panics if mapping fails. Probe enables the clock but does not explicitly disable it on child population failure, which matches persistent sysctl usage.

## Test/Build Signals
On K210, boot should print `K210 system controller`, enable the bus clock, and populate child devices. Early boot must reach full SRAM availability after PLL1 setup.
