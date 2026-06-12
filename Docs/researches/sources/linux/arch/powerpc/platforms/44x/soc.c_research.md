# Research: sources/linux/arch/powerpc/platforms/44x/soc.c

## Purpose
Shared 44x SoC support code, mainly for L2 cache enablement/error handling and generic system reset on IBM/AMCC PPC4xx processors.

## Important APIs/Data Structures
- `dcrbase_l2c`: saved DCR base for the L2 controller.
- `l2c_diag()` and `l2c_error_handler()`: diagnostic readout and interrupt handling for cache/tag parity faults.
- `ppc4xx_l2c_probe()`: locates the L2 cache node, configures SRAM/L2 mode, installs the IRQ handler, and enables snoop regions and cache ports.
- `ppc4xx_reset_system()`: uses DBCR0 reset type, optionally overridden by CPU-node `reset-type`.

## Control Flow
- `arch_initcall(ppc4xx_l2c_probe)` runs during boot, reading `cache-size`, `dcr-reg`, and IRQ properties from the `"ibm,l2-cache"` node.
- It maps DCR bases, requests the error IRQ, temporarily disables interrupts, repurposes SRAM, clears/initializes the L2 controller, sets snoop windows, enables ICU/DCU ports, applies 460EX/GT-specific flags, and logs the enabled L2 size.
- The IRQ handler decodes parity errors and clears status bits, or reports an LRU error.

## Dependencies
- DCR register definitions, IRQ core, OF node parsing, and cache/MMU-related synchronization.

## Integration Points
- Shared by many 44x boards through unconditional Makefile inclusion.
- System reset hook is referenced by most machine descriptors in the directory.

## Risks
- Direct cache-controller programming is highly SoC-specific and timing-sensitive.
- Reset logic spins forever if the hardware reset does not occur.
- Assumes a specific `dcr-reg` layout in device tree.

## Test/Build Signals
- Build signal is unconditional compilation in 44x platforms.
- Runtime signals include `L2-cache enabled` boot logs, working reset behavior, and meaningful parity-error diagnostics when faults are injected.
