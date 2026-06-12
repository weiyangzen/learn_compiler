# Research: sources/linux/arch/powerpc/platforms/83xx/usb_834x.c

## Purpose
This helper configures USB clocking and pinmux for MPC834x-family systems, coordinating dual-role (`dr`) and host (`mph`) USB controller use.

## Important APIs/Data Structures
The public API is `mpc834x_usb_cfg()`. It manipulates SCCR, SICRL, and SICRH state using constants from `mpc83xx.h`.

## Control Flow
The helper maps IMMR space, reads current USB-related clock and mux fields, then consults `fsl-usb2-dr` and `fsl-usb2-mph` DT nodes. It selects clock ratios, pinmux, and UTMI/serial/ULPI settings based on `phy_type` and `dr_mode`, emitting warnings if DR and MPH both want the same port. Finally it writes the combined register values back.

## Dependencies
Depends on OF node/property lookup, MMIO access to IMMR registers, and the 83xx register definitions in `mpc83xx.h`.

## Integration Points
Invoked by boards such as `asp834x.c` and `mpc834x_itx.c`.

## Risks
Clock and mux selection is shared across multiple ports, so conflicting DT descriptions can create invalid combinations. Unsupported PHY types only warn, leaving unclear runtime behavior.

## Test/Build Signals
Build signals are successful linkage into 834x board files. Runtime indicators include warnings about unsupported PHY types or DR/MPH port conflicts.
