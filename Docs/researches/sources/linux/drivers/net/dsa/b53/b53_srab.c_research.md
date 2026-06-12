# Research: sources/linux/drivers/net/dsa/b53/b53_srab.c

## Purpose
This file implements the Switch Register Access Bridge (SRAB) MMIO backend for B53 switches, used on Broadcom iProc/Northstar-like systems. It provides SRAB register access, optional per-port link interrupts, port mux discovery, optional SerDes wiring, and platform driver registration.

## Important APIs/data structures
`struct b53_srab_priv` stores the SRAB register base, optional mux-config mapping, and per-port interrupt state. `struct b53_srab_port_priv` stores IRQ number, enable state, associated B53 device, port number, and detected PHY interface mode. `b53_srab_ops` implements `b53_io_ops` read/write callbacks plus IRQ, phylink capability, PCS selection, SerDes lane mapping, and SerDes link callbacks when configured.

## Control flow
Register access requests SRAB grant by setting `RCAREQ` and polling `RCAGNT`, writes command/status with page/register/op, polls `GORDYN`, transfers data through low/high data registers, and releases grant. Probe allocates platform data from OF match data if needed, maps resource 0, allocates a B53 device, stores driver data, prepares link IRQ metadata, initializes mux/SerDes modes, then calls `b53_switch_register`. IRQ preparation clears pending interrupts, looks up optional named IRQs `link_state_pN`, and enables host interrupts. Per-port IRQ enable requests threaded IRQs; the hard handler acknowledges the port bit and the thread notifies DSA/phylink for SGMII mode. Mux init maps resource 1 and records port 5/4 interface modes, calling `b53_serdes_init` for SGMII.

## Dependencies
The backend depends on platform MMIO resources, interrupts, OF matching, common B53 APIs, and optionally `b53_serdes.c` through `CONFIG_B53_SERDES`. It uses phylink interface mode constants to describe mux-discovered port modes.

## Integration points
It binds compatibles for BCM5301x, BCM11360, BCM58xx, Cygnus, NSP, Omega, and related SRAB blocks. Common B53 port enable/disable invokes its IRQ hooks; common phylink callbacks query its capability hook and optional PCS hook. Remove disables host interrupts before unregistering the switch.

## Risks
`b53_srab_request_grant` loops for 20 iterations but warns only when `i == 5`, which is a notable mismatch in timeout checking. Optional IRQs are non-fatal, so lack of link interrupts must be handled by other link mechanisms. Port 6 is skipped explicitly. Mux/SerDes support depends on a second MMIO resource and `CONFIG_B53_SERDES`; without them, SGMII PCS support is absent. Grant/operation polling failures return `-EIO` and can block all higher-level switch operations.

## Test/build signals
Build signals include SRAB with and without SerDes enabled. Runtime signals include successful SRAB grant/command completion, switch registration, host interrupt enable/disable, optional link IRQ requests, mux mode log messages for ports 4/5, and phylink receiving SGMII/RGMII/MII/GMII capabilities according to mux state.
