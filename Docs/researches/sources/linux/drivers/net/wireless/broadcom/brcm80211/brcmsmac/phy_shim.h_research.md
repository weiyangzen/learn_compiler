# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmsmac/phy_shim.h

## Purpose
This header declares the PHY shim interface used by brcmsmac PHY code and collects PHY-facing constants for radar classification, antenna selection, preamble modes, transmit-power table indexing, and chain forcing.

## Important APIs/Data Structures
The public opaque type is `struct phy_shim_info`, created by `wlc_phy_shim_attach` and destroyed by `wlc_phy_shim_detach`. The header declares all `wlapi_*` service functions implemented by `phy_shim.c`.

Important constants include `RADAR_TYPE_*`, French radar pulse width tolerances, `ANTSEL_*`, RX diversity values, HT receive antenna limits, `BRCMS_N_PREAMBLE_*`, `WL_TX_POWER_*` rate-index ranges, `WL_TX_POWER_F_*` flags, and `BRCMS_N_TXRX_CHAIN*`.

## Control Flow
The header itself has no runtime control flow. It defines the contract: PHY code gets a shim pointer, then uses the declared helpers for timers, interrupts, BMAC shared memory, core reset, MAC suspend/enable, clock/PLL control, wake overrides, template RAM, object memory, and rate-table offsets.

## Dependencies
It includes `types.h` for forward declarations and shared Broadcom types. Function declarations depend on `struct brcms_hardware`, `struct brcms_info`, `struct brcms_c_info`, and `struct wlapi_timer` being visible or forward-declared in the including context.

## Integration Points
This file is included by PHY-layer code and by the shim implementation. The constants are consumed by PHY calibration, radar/DFS handling, antenna selection, and transmit-power code that must agree with brcmsmac's table layouts.

## Risks
Transmit-power index constants are table contracts; changing an index or count can corrupt PHY power lookup. The header declares `wlapi_high_update_phy_mode`, but the listed implementation file does not define it, so build correctness depends on another file or configuration providing it. Opaque timer casts in the implementation make the declared timer API sensitive to hidden type compatibility.

## Test/Build Signals
Compile brcmsmac PHY users that include this header. Test signals include correct power-index lookups for legacy, OFDM, and MCS ranges; radar type propagation; antenna diversity settings; and link success through shim calls that manipulate BMAC state.
