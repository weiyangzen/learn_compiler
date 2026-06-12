# Research: sources/linux/drivers/net/phy/mediatek/mtk-phy-lib.c

## Purpose

`mtk-phy-lib.c` provides common helper code for MediaTek Ethernet PHY drivers. It centralizes token-ring debug-register access, standard page read/write callbacks, and hardware LED control helpers shared by MediaTek gigabit and 2.5G PHY drivers.

## Important APIs/Data Structures

- `__mtk_tr_access()`, `__mtk_tr_read()`, and `__mtk_tr_write()` implement low-level token-ring command and data access through PHY registers `0x10`, `0x11`, and `0x12`.
- `__mtk_tr_modify()`, `__mtk_tr_set_bits()`, and `__mtk_tr_clr_bits()` modify token-ring data without changing pages. These are exported for callers that already control page selection.
- `mtk_tr_modify()` wraps `__mtk_tr_modify()` with `phy_select_page(MTK_PHY_PAGE_EXTENDED_52B5)` and `phy_restore_page(MTK_PHY_PAGE_STANDARD, 0)`.
- `mtk_phy_read_page()` and `mtk_phy_write_page()` implement phylib `.read_page` and `.write_page` callbacks using `MTK_EXT_PAGE_ACCESS`.
- `mtk_phy_led_hw_is_supported()`, `mtk_phy_led_hw_ctrl_set()`, `mtk_phy_led_hw_ctrl_get()`, `mtk_phy_led_num_dly_cfg()`, `mtk_phy_hw_led_on_set()`, `mtk_phy_hw_led_blink_set()`, and `mtk_phy_leds_state_init()` implement the LED trigger and forced-state contract.
- The LED helpers use `struct mtk_socphy_priv` from `mtk.h`; its `led_state` bitmap stores forced-on, forced-blink, and netdev-trigger state separately for LED0 and LED1.

## Control Flow

Token-ring callers either use the public `mtk_tr_modify()` wrapper, which switches to the MediaTek token-ring page, or the double-underscore helpers when the caller already selected that page. LED setup flows from phylib/LED class callbacks into support validation, rule-to-register translation, MMD register writes under `MDIO_MMD_VEND2`, and cached state updates in `priv->led_state`. `mtk_phy_leds_state_init()` refreshes the state bitmap by calling the driver's `.led_hw_control_get` callback for both LED indices.

## Dependencies

The file depends on phylib MDIO helpers, including raw `__phy_read()`/`__phy_write()`, page switching helpers, MMD accessors, and LED trigger bit definitions such as `TRIGGER_NETDEV_LINK`, `TRIGGER_NETDEV_RX`, and `TRIGGER_NETDEV_TX`. It depends on `mtk.h` for register addresses, LED masks, shared state layout, and function prototypes.

## Integration Points

The exported token-ring helpers are used by MediaTek PHY drivers such as `mtk-ge.c` and likely other MediaTek PHY modules in the same directory. Page callbacks plug into `struct phy_driver`. LED helpers are intended to be wired into driver-specific LED callbacks with per-PHY `on_set`, `rx_blink_set`, and `tx_blink_set` masks, allowing gigabit and 2.5G variants to share logic while advertising different supported link speeds.

## Risks

The double-underscore token-ring helpers do not select or restore pages; using them from the wrong page can silently access unrelated registers. `mtk_tr_modify()` restores to the standard page unconditionally, so callers that need a different active page must reselect it afterward. LED state uses bit offsets separated by 16 bits per LED; index validation prevents out-of-range access, but any future expansion beyond two LEDs requires revisiting that layout. `mtk_phy_led_hw_ctrl_set()` writes the blink register with a full value rather than a masked modify, so callers must pass complete blink semantics for the target LED.

## Test/Build Signals

Build signals include successful compilation of MediaTek PHY modules that include `mtk.h` and link against the exported symbols. Runtime signals include correct page restoration after token-ring writes, no MDIO errors from MMD LED accesses, correct LED behavior for netdev triggers and forced on/blink modes, and stable behavior when LED state is queried after boot or resume.
