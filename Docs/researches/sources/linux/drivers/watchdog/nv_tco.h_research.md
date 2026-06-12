# Research: sources/linux/drivers/watchdog/nv_tco.h

## Purpose
This header defines the NVIDIA TCO watchdog register address helpers and chipset-specific bit masks used by `nv_tco.c`. It isolates the I/O-port layout, status bits, halt bit, SMI enable offset, and reboot-enable PCI config bit.

## Important APIs/data structures
Macros `TCO_RLD(base)`, `TCO_TMR(base)`, `TCO_STS(base)`, and `TCO_CNT(base)` compute register addresses from the TCO base. Status masks include `TCO_STS_BOOT_STS`, `TCO_STS_TCO_INT_STS`, `TCO_STS_TCO2TO_STS`, and aggregate `TCO_STS_RESET`. `TCO_CNT_TCOHALT` controls halting. `MCP51_SMBUS_SETUP_B_TCO_REBOOT` and `MCP51_SMI_EN_TCO` describe chipset integration bits outside the TCO block.

## Control flow
The header has no executable control flow. Runtime code includes it to reload, start, stop, set heartbeat, clear status, disable SMI, and alter reboot-inhibit behavior.

## Dependencies
It depends only on C preprocessor use by `nv_tco.c`; the actual I/O operations are supplied by the including file.

## Integration points
The macros are the contract between the NVIDIA TCO driver and the chipset register map. `MCP51_SMI_EN(base)` intentionally derives an SMI register address from the TCO base by subtracting the TCO offset back to the chipset I/O base.

## Risks
All address helpers assume the TCO base discovered by `nv_tco.c` is valid and aligned to the chipset layout. The comment notes the boot-status bit is unreliable, so the driver relies on timeout status bits instead. Incorrect macro use can touch unrelated chipset I/O ports.

## Test/build signals
Build signals are macro expansion in `nv_tco.c`. Runtime signals include correct TCO status clearing, halt-bit transitions, SMI disable writes at the derived address, and PCI config reboot-bit changes matching the masks in this header.
