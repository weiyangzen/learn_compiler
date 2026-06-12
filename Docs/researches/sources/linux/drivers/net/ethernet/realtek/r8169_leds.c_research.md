# Research: sources/linux/drivers/net/ethernet/realtek/r8169_leds.c

## Purpose

This file implements optional LED class integration for Realtek r8169-family NICs. It registers per-port LED class devices and maps the netdev LED trigger's link/activity modes to RTL8168 and RTL8125 hardware LED control registers.

## Important APIs/Data Structures

- `struct r8169_led_classdev` wraps `struct led_classdev` with the owning netdevice and LED index.
- `r8169_trigger_mode_is_valid()` rejects unsupported half/full duplex trigger flags and requires RX/TX activity flags to be paired.
- RTL8168 helpers support link 10/100/1000 and activity bits through `rtl8168_get_led_mode()` and `rtl8168_led_mod_ctrl()`.
- RTL8125 helpers support link 10/100/1000/2500 and activity bits through `rtl8125_get_led_mode()` and `rtl8125_set_led_mode()`.
- `rtl8168_init_leds()`, `rtl8125_init_leds()`, and `r8169_remove_leds()` allocate, register, unregister, and free LED class devices.

## Control Flow

- Initialization allocates an array with one sentinel entry, initializes each LED class device with name, netdev trigger, retained shutdown flag, hardware-control callbacks, and registers it with the netdevice device.
- Hardware-control support checks validate trigger flags; unsupported modes switch the LED off and return `-EOPNOTSUPP`.
- Hardware-control set callbacks translate trigger flags to hardware mode bits and write them through r8169 hardware helpers.
- Hardware-control get callbacks read current hardware mode, translate mode bits back to trigger flags, and for RTL8168 clear unsupported Option2 mode if present.
- Removal walks registered LED entries until the sentinel with no `ndev`, unregisters each LED class device, then frees the array.

## Dependencies

- Depends on Linux LED class and netdev trigger APIs plus `uapi/linux/uleds.h` trigger flag definitions.
- Depends on r8169 hardware helper prototypes from `r8169.h`.
- Built only when `CONFIG_R8169_LEDS` adds this object to the r8169 composite driver.

## Integration Points

- Called from r8169 main code for supported RTL8168 or RTL8125 devices when LED support is enabled.
- Exposes LED controls through the kernel LED subsystem under the associated netdevice device.
- Uses `r8169_get_led_name()` to produce stable LED names consistent with the main driver.

## Risks

- Trigger validation intentionally disallows duplex-only indications and requires RX/TX activity symmetry; userspace requests outside that model are rejected.
- `led_cdev->name` is assigned from a stack buffer in setup functions, which is unusual and depends on LED core behavior copying or otherwise safely consuming the name during registration.
- Registration errors are ignored, so partial LED availability is possible and removal must tolerate entries that may not have registered successfully.
- Hardware mode bit layouts differ between RTL8168 and RTL8125; mixing helper paths would program wrong LED behavior.

## Test/Build Signals

- Build signal: `CONFIG_R8169_LEDS=y` with valid LED dependencies should compile and link `r8169_leds.o`.
- Runtime signal: supported devices should expose three RTL8168 LEDs or four RTL8125 LEDs with `netdev` hardware trigger support.
- Control signal: setting link/activity trigger flags should update hardware mode bits and reading them back should reconstruct the same supported flags.
- Negative signal: half-duplex, full-duplex, or RX-only/TX-only trigger modes should return `-EOPNOTSUPP` and switch the LED off.
