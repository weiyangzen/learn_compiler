# Research: sources/linux/drivers/net/dsa/realtek/rtl8366rb.h

## Purpose
This header provides RTL8366RB constants and private structures shared by the main chip driver and optional LED support. It defines port counts, LED register layout, LED group modes, optional LED object storage, and the chip-private `struct rtl8366rb`.

## Important APIs/Data Structures
Key constants include `RTL8366RB_PORT_NUM_CPU`, `RTL8366RB_NUM_PORTS`, `RTL8366RB_PHY_NO_MAX`, `RTL8366RB_NUM_LEDGROUPS`, and `RTL8366RB_PHY_ADDR_MAX`. LED definitions cover blink-rate registers, per-group trigger control, manual LED control registers, bit masks, and `enum rtl8366_ledgroup_mode`. When LED support is enabled, `struct rtl8366rb_led` embeds a `led_classdev`. `struct rtl8366rb` stores `max_mtu[]`, `pvid_enabled[]`, and optionally the two-dimensional LED array.

## Control Flow
This file has no runtime control flow, but its conditional compilation controls whether `rtl8366rb_setup_leds()` is a real external function or an inline no-op. The main driver uses the constants during setup, MTU changes, PHY validation, and LED fallback behavior. The LED implementation uses the register and enum definitions to switch groups between hardware-trigger modes and forced manual mode.

## Dependencies
The header includes `realtek.h` for `struct realtek_priv` and related Realtek definitions. It assumes LED class types are available when `CONFIG_NET_DSA_REALTEK_RTL8366RB_LEDS` is enabled through surrounding kernel config dependencies.

## Integration Points
`rtl8366rb.c` includes this header for chip limits, private state, and the always-available `rb8366rb_set_ledgroup_mode()` declaration. `rtl8366rb-leds.c` includes it for LED object layout and register definitions. The no-op LED setup path lets the main driver call `rtl8366rb_setup_leds()` unconditionally when LED support is disabled at build time.

## Risks
The LED group model is shared across ports, so the header's per-port LED matrix can imply finer-grained control than the hardware actually provides. Changes to `RTL8366RB_NUM_PORTS` or `RTL8366RB_NUM_LEDGROUPS` affect array sizes in private state and must stay aligned with chip driver assumptions. The conditional LED structure changes `struct rtl8366rb` layout across builds, which is fine for a private allocation but important for debugging.

## Test/Build Signals
Build validation should cover both LED-enabled and LED-disabled configurations. In LED-disabled builds, the inline no-op must satisfy the main driver's call sites. In LED-enabled builds, the LED structure and declarations must match `rtl8366rb-leds.c` and register manual LEDs correctly.
