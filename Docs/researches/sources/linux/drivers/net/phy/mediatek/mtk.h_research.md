# Research: sources/linux/drivers/net/phy/mediatek/mtk.h

## Purpose

`mtk.h` is the shared private header for MediaTek Ethernet PHY drivers. It defines common pages, registers, LED trigger masks, shared private state, and helper prototypes used by MediaTek PHY implementation files.

## Important APIs/Data Structures

- Page and control definitions include `MTK_EXT_PAGE_ACCESS`, `MTK_PHY_PAGE_STANDARD`, `MTK_PHY_PAGE_EXTENDED_1`, `MTK_PHY_PAGE_EXTENDED_52B5`, `MTK_PHY_AUX_CTRL_AND_STATUS`, and `MTK_PHY_ENABLE_DOWNSHIFT`.
- LED MMD register definitions cover `MTK_PHY_LED0_ON_CTRL`, `MTK_PHY_LED1_ON_CTRL`, `MTK_PHY_LED0_BLINK_CTRL`, and `MTK_PHY_LED1_BLINK_CTRL`.
- LED bit masks describe link, duplex, forced-on, polarity, enable, RX/TX activity, collision, idle error, and 2.5G link/activity triggers.
- `MTK_GPHY_LED_*` and `MTK_2P5GPHY_LED_*` macros group default LED capability sets for gigabit and 2.5G PHYs.
- `struct mtk_socphy_priv` currently contains `unsigned long led_state`, used by common LED helpers to cache per-LED force and netdev-trigger state.
- Function prototypes expose token-ring helpers, page callbacks, LED validation/control helpers, and LED state initialization.

## Control Flow

This header has no executable control flow. Its role is to define the contracts that source files use during PHY probe/init, token-ring tuning, page access, and LED class operations. Drivers include the header, allocate or assign `struct mtk_socphy_priv` as their `phydev->priv` when using LED helpers, and bind the declared functions into `struct phy_driver` callbacks.

## Dependencies

The header assumes Linux bit macros such as `BIT()` and `GENMASK()` are available through the including C file's kernel headers. The function declarations depend on `struct phy_device`, which is provided by phylib headers included by users of this header. LED trigger semantics depend on the common Linux netdev LED trigger model used by `mtk-phy-lib.c`.

## Integration Points

`mtk-ge.c` uses the page constants, downshift bit, token-ring helper, and page callbacks declared here. `mtk-phy-lib.c` implements all declared helper functions and uses the LED mask definitions. Other MediaTek PHY files in the same directory can reuse the gigabit and 2.5G LED sets and the token-ring/page helpers without duplicating register definitions.

## Risks

Because this header defines shared register meanings, changing a mask or grouped LED macro can affect multiple PHY variants. The typo-like `MTK_GPHY_LED_TX_BLINK_SET` currently mirrors RX blink bits, and any consumer relying on it will inherit that behavior. The header does not include its own phylib or bitops headers, so it relies on include ordering from C files. `struct mtk_socphy_priv` is small but part of the internal helper ABI; adding fields is low risk, but changing `led_state` semantics would require coordinated updates in every LED helper user.

## Test/Build Signals

Build signals are compile-time: all MediaTek PHY sources including this header must see definitions for `BIT`, `GENMASK`, and `struct phy_device`, and all declared helper functions must resolve when their modules are linked. Runtime signals are indirect through users: page switching must access the expected register, downshift writes must hit the aux status register, and LED trigger sets must match hardware behavior on gigabit and 2.5G PHYs.
