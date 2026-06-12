# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/stmmac_pcs.h

## Purpose

This header defines the STMMAC integrated PCS interface shared by PCS implementation and MAC core code. It supplies register bit definitions, PCS metadata structures, phylink conversion helpers, and the inline autonegotiation-control helper.

## Important APIs/data structures

`struct stmmac_pcs_info` describes register layout supplied by a MAC variant: PCS offset, RGSMII offset, RGSMII status mask, and interrupt mask. `struct stmmac_pcs` holds runtime state: `stmmac_priv`, PCS and RGSMII register bases, masks, embedded `struct phylink_pcs`, and `support_tbi_rtbi`.

The header declares `stmmac_integrated_pcs_irq()`, `stmmac_integrated_pcs_get_phy_intf_sel()`, and `stmmac_integrated_pcs_init()`.

## Control flow

The main inline flow is `dwmac_ctrl_ane()`: read the AN control register, set or clear auto-negotiation enable, set restart when enabling, optionally set SGMII RAL for MAC-to-MAC SGMII, and write the value back. The header itself does not schedule work; it exposes primitives called by `stmmac_pcs.c` and MAC variant code.

## Dependencies

It includes Linux phylink, slab, I/O helpers, and `common.h`. It forward-declares `struct stmmac_priv` and relies on kernel bit macros such as `BIT_U32()`.

## Integration points

`struct phylink_pcs` is embedded inside `struct stmmac_pcs`, making this header the bridge between Linux phylink and STMMAC private state. MAC-specific code can provide a `stmmac_pcs_info` to initialize the common PCS implementation, and interrupt code can call the declared IRQ helper.

## Risks

`dwmac_ctrl_ane()` preserves unrelated control bits but unconditionally sets restart on enable. Callers must pass the correct register base and reverse-SGMII flag. Register offsets are intentionally minimal here; bad offset data from a MAC variant would not be caught by the header.

## Test/build signals

Compile coverage checks that phylink and STMMAC common declarations are available. Runtime signal comes indirectly from PCS init, autonegotiation restart, and phylink link-state behavior in the implementation file.
