# Research: sources/linux/drivers/memory/pl353-smc.c

## Purpose
This AMBA driver handles the ARM PL353 static memory controller wrapper used by Xilinx platforms. It enables required clocks, supports basic suspend/resume clock gating, and instantiates a supported flash or NAND child.

## Important APIs/Data Structures
`struct pl353_smc_data` stores the `memclk` and `apb_pclk`/AXI clock handles. `pl353_smc_supported_children` accepts `cfi-flash` and `arm,pl353-nand-r2p1`. The driver matches AMBA ID `0x00041353` with mask `0x000fffff`.

## Control Flow
Probe allocates state, enables `apb_pclk` and `memclk`, stores driver data, scans available child nodes, creates the first supported child platform device, and fails if no matching child exists. Suspend disables both clocks. Resume enables the AXI/APB clock first, then memory clock, and unwinds the AXI clock if memory clock enable fails.

## Dependencies
The driver depends on AMBA bus support, clock APIs, OF child matching, platform child creation, and simple device PM ops.

## Integration Points
It is a parent/wrapper for either CFI flash or PL353 NAND. Only a single supported child is created even if more children are present. Child probing is delayed until the controller clocks are enabled.

## Risks
Unsupported children are only warned about and skipped. Multiple supported children are not supported because the loop breaks after the first match. There is no register programming here, so timing/configuration must be handled elsewhere or by firmware/child drivers.

## Test/Build Signals
Build signals are AMBA module registration and PM ops compilation. Runtime signals include clock enable success, exactly one child device creation for supported DT nodes, `-ENODEV` when no child matches, and suspend/resume clock sequencing.
