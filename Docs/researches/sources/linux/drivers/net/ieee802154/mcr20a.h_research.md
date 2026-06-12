# Research: sources/linux/drivers/net/ieee802154/mcr20a.h

## Purpose
Register map and bitfield definition header for the NXP MCR20A transceiver driver. It names direct-access registers, indirect registers, interrupt bits, PHY control fields, filtering controls, clock/power controls, and radio calibration/test fields consumed by `mcr20a.c`.

## Important APIs/Data Structures
- Direct access register macros: `DAR_IRQ_STS*`, `DAR_PHY_CTRL*`, `DAR_RX_FRM_LEN`, `DAR_PLL_*`, `DAR_PA_PWR`, `DAR_CLK_OUT_CTRL`, and `DAR_PWR_MODES`.
- Indirect access register macros: MAC address/PAN registers, `IAR_RX_FRAME_FILTER`, PLL duplicates, dual-PAN controls, CCA/RSSI/LQI, timers, sequence manager, test mode, and calibration blocks.
- Bitfield masks and shifts define IRQ status, sequence control, CCA mode, promiscuous mode, source address control, clock output, power modes, and frame filtering.

## Control Flow
This header has no executable flow. Its constants drive the regmap policies, initialization sequences, register writes, update-bit operations, and IRQ decoding in the driver implementation.

## Dependencies
- Requires the kernel `BIT()` macro through the including C file.
- Semantically coupled to MCR20A silicon documentation and to the register access functions in `mcr20a.c`.

## Integration Points
- `mcr20a.c` uses these names in DAR/IAR readable/writeable/volatile callbacks, PHY initialization, channel programming, address filters, CCA configuration, promiscuous mode, and interrupt handling.
- The macros encode the hardware contract between Linux's WPAN settings and the radio register layout.

## Risks
- A typo in a register address, mask, or shift silently programs the wrong hardware field and can be difficult to diagnose from the mac802154 layer.
- Some names contain spelling mistakes in comments, which is low risk, but bit macros need closer scrutiny than prose.
- `IAR_ANT_AGC_CTRL_ANTX_MASK` references `AR_ANT_AGC_CTRL_ANTX_SHIFT`, which appears to lack the `I` prefix and is a compile-time risk if the macro is used.

## Test/Build Signals
- Compile `mcr20a.c` with this header and warnings enabled to catch macro-name mistakes.
- Runtime validation comes from register-level behavior: channel changes, RX/TX IRQs, CCA mode changes, address filtering, and promiscuous-mode transitions working on real hardware.
