# Research: sources/linux/drivers/phy/renesas/r8a779f0-ether-serdes.c

## Purpose

This driver provides the Renesas R-Car S4-8 `r8a779f0` Ethernet SERDES block as three generic PHY channels. It performs common SERDES initialization, channel-specific SGMII or USXGMII programming, speed selection, and link-up monitoring.

## Important APIs/Data Structures

`struct r8a779f0_eth_serdes_drv_data` owns the shared mapped address, platform device, reset control, three channels, and a common `initialized` flag. `struct r8a779f0_eth_serdes_channel` stores its parent pointer, generic PHY, per-channel address, selected `phy_interface_t`, speed, and channel index.

`r8a779f0_eth_serdes_ops` exposes `.init`, `.exit`, `.power_on`, `.set_mode`, and `.set_speed`. `r8a779f0_eth_serdes_xlate()` maps a phandle argument to one of the three channels. Low-level helpers perform banked register writes and reads via `R8A779F0_ETH_SERDES_BANK_SELECT`.

## Control Flow

Probe allocates driver data, maps the common resource, gets the reset control, creates three PHYs with channel addresses spaced by `R8A779F0_ETH_SERDES_OFFSET`, registers an OF PHY provider, and enables runtime PM while taking a runtime reference.

`init()` runs `r8a779f0_eth_serdes_hw_init()` once for the shared block. That function resets hardware, waits for RAM/common readiness on all channels, writes common settings, and waits for common status bits. `set_mode()` accepts only Ethernet mode with GMII, SGMII, or USXGMII submodes, although later channel programming handles SGMII and USXGMII explicitly. `set_speed()` stores the requested link speed. `power_on()` performs late channel programming through `r8a779f0_eth_serdes_hw_init_late()`, applying interface-specific register sequences, speed programming, handshake waits, and link-up polling with retry restart.

## Dependencies

The file depends on generic PHY, Linux network PHY interface constants, platform device, OF, reset framework, runtime PM, MMIO access, delays, and atomic polling. It matches `renesas,r8a779f0-ether-serdes`.

## Integration Points

Ethernet MAC drivers consume one SERDES channel by phandle argument. Consumers must call `phy_set_mode_ext()` or equivalent with Ethernet submode before power-on, and set link speed before channel speed programming matters. Runtime PM is kept active for the platform device after probe until remove.

## Risks

The datasheet names are absent in the file comments, so most register sequences are hard-coded magic values; maintenance risk is high when adding modes or revisions. `set_mode()` accepts GMII, but channel programming does not have a GMII case and will return `-EOPNOTSUPP` later. The shared `initialized` flag is cleared by any channel exit, which can force common reinit while other channels may still be active. Speed handling recognizes only selected SGMII speeds in code paths and does not validate unsupported speed values at `set_speed()`. Link-up polling uses only three retries and restart pulses, so marginal hardware can fail power-on.

## Test/Build Signals

Build coverage requires generic PHY, reset, runtime PM, OF, and network PHY interface headers. Runtime signals include successful reset, common RAM readiness, per-channel polling at the documented offsets, and link-up detection. Integration tests should cover all three phandle indices, SGMII at 100 and 1000 Mbps, USXGMII, unsupported GMII behavior, concurrent channel users, and remove-time runtime PM balancing.
