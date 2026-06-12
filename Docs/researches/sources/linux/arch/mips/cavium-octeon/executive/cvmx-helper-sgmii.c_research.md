# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-sgmii.c

## Purpose
Provides SGMII and PICMG interface initialization, autonegotiation management, and link-speed programming through PCS and GMX blocks.

## Important APIs/Data Structures
- Initialization helpers: `__cvmx_helper_sgmii_hardware_init_one_time()`, `__cvmx_helper_sgmii_hardware_init_link()`, and `__cvmx_helper_sgmii_hardware_init_link_speed()`.
- Interface hooks: `__cvmx_helper_sgmii_probe()`, `__cvmx_helper_sgmii_enable()`, `__cvmx_helper_sgmii_link_get()`, and `__cvmx_helper_sgmii_link_set()`.
- Uses `union cvmx_helper_link_info` for link representation and numerous PCS/GMX control/status unions.

## Control Flow
Probe force-enables the GMX interface to avoid errata GMX-700 and reports four logical ports. Enable first runs `__cvmx_helper_sgmii_hardware_init()`, which configures GMX, performs one-time PCS advertisement/timer setup per port, and in simulation immediately seeds link state. One-time init picks timer values based on 1000BASE-X versus SGMII mode and writes the relevant advertisement register, including PHY-mode SGMII advertisement when required. Link init resets PCS, restarts autonegotiation, and waits for completion unless in simulation. Link-get handles simulation and loopback special cases, then either reads PHY-mode PCS negotiation results or defers to board-specific link state in MAC mode. Link-set always reruns low-level PCS link init, then disables GMX, waits for idle, rewrites duplex/speed/sampling-point fields, programs slot/burst timing, and restores the original enable state.

## Dependencies
Relies on `cvmx_sysinfo_get()`, helper port translation utilities, board link fallback, interrupt enable helpers, and PCS/GMX register definitions. Simulator behavior is explicitly special-cased.

## Integration Points
`cvmx-helper.c` dispatches SGMII and PICMG interfaces here for enumeration, probing, enabling, and link maintenance. This file also consumes board-policy helpers when ports operate in MAC mode against external PHY devices.

## Risks
The 1000BASE-X link-get path is marked `FIXME`, so that mode is not fully implemented. Link-set reinitializes PCS on every call, which can be disruptive. The file also depends on correct interpretation of MAC-mode versus PHY-mode wiring, and autonegotiation timeouts return link-down without further recovery.

## Test/Build Signals
Primary runtime signals are timeout prints from reset/idle waits and the resulting `union cvmx_helper_link_info` values. Successful enablement also surfaces through enabled PCS/PCSX/GMX interrupts and stable link-up behavior after helper initialization.
