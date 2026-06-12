# Research: sources/linux/drivers/net/dsa/realtek/rtl8366rb-leds.c

## Purpose
This file implements optional LED class support for the RTL8366RB switch. It maps per-port, per-LED-group firmware nodes to Linux LED class devices and controls the switch's manual LED registers when userspace changes brightness.

## Important APIs/Data Structures
The core state is `struct rtl8366rb_led` from `rtl8366rb.h`, containing the port number, LED group, parent `realtek_priv`, and embedded `led_classdev`. `rtl8366rb_led_group_port_mask()` translates a LED group and port into the correct bitfield mask for `RTL8366RB_LED_0_1_CTRL_REG` or `RTL8366RB_LED_2_3_CTRL_REG`. `rtl8366rb_setup_leds()` is the exported entry used by the main chip driver.

## Control Flow
`rtl8366rb_setup_leds()` walks all DSA ports, looks for a `leds` child under each port node, then registers each child through `rtl8366rb_setup_led()`. Setup reads the LED group from the `reg` property, initializes the cached `rtl8366rb_led`, applies the firmware default state by either reading or forcing the hardware LED bit, assigns the blocking brightness callback, creates a deterministic LED devicename, and registers the class device. Brightness changes call `rtl8366rb_cled_brightness_set_blocking()`, which updates the hardware LED bit and switches the LED group to `RTL8366RB_LEDGROUP_FORCE`.

## Dependencies
The file depends on `CONFIG_NET_DSA_REALTEK_RTL8366RB_LEDS`, Linux LED class APIs, OF/fwnode LED properties, DSA port iteration, `regmap`, and `rb8366rb_set_ledgroup_mode()` from `rtl8366rb.c`. Register definitions and storage for LED instances come from `rtl8366rb.h`.

## Integration Points
The main RTL8366RB setup calls `rtl8366rb_setup_leds()` unless LEDs are globally disabled by the Realtek common property. Device tree port LED nodes are the external configuration surface. LED class registration exposes the LEDs to userspace, while the switch-wide LED group mode still shares trigger/force state across all ports in the same group.

## Risks
Forcing a group to manual mode affects all ports in that LED group, not just the individual LED being toggled. The generated `devicename` is allocated with `kasprintf()` and is not explicitly freed after registration failure or success in this file. Invalid `reg` values are rejected, but firmware with duplicate LED group definitions for a port would alias the same stored `rtl8366rb_led`. Hardware-trigger behavior and manual LED behavior are mutually coupled through shared group mode.

## Test/Build Signals
Build coverage requires the LED option enabled and the main RTL8366RB driver resolving `rtl8366rb_setup_leds()`. Runtime signals include successful LED class device creation from port child nodes, correct default-state handling for `on`, `off`, and `keep`, and visible/manual LED toggling through sysfs without breaking switch setup.
