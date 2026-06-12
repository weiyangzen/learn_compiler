# Research: sources/linux/arch/powerpc/include/asm/mpc52xx_psc.h

## Purpose
Defines the shared register layout and bit encodings for MPC52xx/MPC512x Programmable Serial Controllers. Because the PSC can back UART, AC97, IrDA, I2S, SPI, and related modes, this header acts as the common register contract for multiple drivers.

## Important APIs/Data Structures
Important content includes the mode/status/interrupt/control bit macros (`MPC52xx_PSC_SR_*`, `MPC52xx_PSC_RX_ENABLE`, `MPC52xx_PSC_MODE_*`, `MPC52xx_PSC_SICR_*`, FIFO bits, etc.) and the structures `mpc52xx_psc`, `mpc52xx_psc_fifo`, `mpc512x_psc_fifo`, and `mpc5125_psc`.

## Control Flow
There is no executable flow here; instead, drivers use the register structure overlays and bit definitions to sequence mode selection, RX/TX enablement, interrupt handling, and FIFO operations appropriate to the selected PSC function.

## Dependencies
Dependencies are low-level architecture types and the various PSC-capable drivers that include the header. The maximum PSC count is config-sensitive via `CONFIG_PPC_MPC512x`.

## Integration Points
Integration points include serial drivers, AC97 or audio drivers, SPI/I2S support, IR modes, and any board code that configures PSC pins or clocks before a driver probes.

## Risks
Risk is high enough for maintenance because one header serves many mutually exclusive hardware personalities. A driver can easily apply a valid bit definition in the wrong functional mode or to the wrong SoC generation.

## Test/Build Signals
Build signals should include UART and non-UART PSC driver configurations on MPC52xx and MPC512x. Runtime validation should exercise at least one FIFO-heavy path and one alternate mode such as AC97, SPI, or I2S.
