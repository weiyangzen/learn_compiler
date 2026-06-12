# Research: sources/linux/arch/powerpc/sysdev/fsl_pmc.c

## Purpose
Provides simple standby suspend support for older Freescale PMC blocks by asserting the sleep bit and waiting for firmware/hardware to clear it on resume.

## Important APIs/Data Structures
`struct pmc_regs` models `devdisr`, `devdisr2`, and `pmcsr`, with `PMCSR_SLP` as the relevant bit. Global state is `pmc_dev` and `pmc_regs`. `pmc_suspend_ops` supplies `.valid` and `.enter`.

## Control Flow
Probe maps the PMC registers and installs `pmc_suspend_ops` globally through `suspend_set_ops()`. Suspend requests are accepted only for `PM_SUSPEND_STANDBY`. `pmc_suspend_enter()` sets the sleep bit, then on resume polls until hardware clears it or times out, logging an error on failure.

## Dependencies
Depends on platform bus/OF mapping and the generic suspend framework.

## Integration Points
Acts as the platform suspend provider for systems with `fsl,mpc8548-pmc` or `fsl,mpc8641d-pmc` compatible nodes.

## Risks
The implementation is intentionally narrow: only standby is supported, and there is no explicit teardown or multi-instance handling. Timeout handling is the only guard against a broken resume handshake.

## Test/Build Signals
Built under `CONFIG_FSL_PMC`. Runtime success is visible when standby suspend enters and resumes cleanly. Failure is logged as waiting too long for the `SLP` bit to clear.
