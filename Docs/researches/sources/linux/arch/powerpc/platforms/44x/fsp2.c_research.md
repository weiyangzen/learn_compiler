# Research: sources/linux/arch/powerpc/platforms/44x/fsp2.c

## Purpose
Board file for IBM FSP-2 systems based on 476FPE. Beyond standard OF population, it configures machine-check and error-reporting hardware and installs fatal IRQ handlers for bus, CMU, configuration, OPBD, DDR, and reset-warning events.

## Important APIs/Data Structures
- Error-source compatibility strings like `FSP2_BUS_ERR` and `FSP2_MCUE`.
- Diagnostic helpers `l2regs()` and `show_plbopb_regs()`.
- Fatal interrupt handlers `bus_err_handler()`, `cmu_err_handler()`, `conf_err_handler()`, `mcue_handler()`, `rst_wrn_handler()`.
- `fsp2_irq_init()`: combines UIC initialization with critical IRQ registration.

## Control Flow
- `fsp2_probe()` validates DT compatibility, clears selected PLB6 errors, works around TVSENSE reset/FIR conditions, enables large sets of L2 machine-check and interrupt sources, and turns on configuration-logic parity reporting.
- `critical_irq_setup()` walks DT nodes by compatibility string and requests the corresponding IRQs.
- Most handlers dump extensive register state and then call `panic()`, treating these events as fatal diagnostics rather than recoverable conditions.

## Dependencies
- DCR/CMU/L2 register definitions from `fsp2.h`.
- UIC interrupt framework, OF IRQ helpers, and ppc4xx reset support.

## Integration Points
- Machine descriptor installs `fsp2_irq_init()` rather than plain `uic_init_tree()`.
- Register dumps are intended to aid low-level hardware failure analysis on FSP-2 platforms.

## Risks
- Handlers intentionally panic; any false-positive interrupt source becomes a hard stop.
- Probe code writes many undocumented or board-specific magic values into error-reporting hardware.
- Strong dependence on DT-compatible nodes for interrupt hookup.

## Test/Build Signals
- Build signal is successful compilation when `CONFIG_FSP2=y`.
- Runtime signals include IRQ registration for the named error nodes and detailed panic diagnostics on triggered faults.
