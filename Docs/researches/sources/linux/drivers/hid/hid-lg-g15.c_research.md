# Research: sources/linux/drivers/hid/hid-lg-g15.c

## Purpose

`hid-lg-g15.c` handles Logitech gaming keyboard and keypad extra controls for G13, G11/G15, G15 v2, G510, G510 with USB audio, and Z-10 speakers. It disables hardware keyboard emulation for macro keys when possible, exposes macro/LCD/menu keys through dedicated input devices, and registers LED class devices for keyboard backlight, LCD/power-on backlight, macro preset LEDs, and macro record LEDs.

## Important APIs and Data Structures

- `enum lg_g15_model` selects product behavior for G13, G15, G15 v2, G510, G510 USB-audio variant, and Z-10.
- `enum lg_g15_led_type` indexes keyboard/LCD brightness and macro LED slots.
- `struct g13_input_report` models the packed G13 raw report with joystick axes and unaligned keybits.
- `struct lg_g15_led` wraps either a normal LED class device or multicolor LED class device plus cached brightness/color state.
- `struct lg_g15_data` stores DMA-aligned transfer buffer, mutex, deferred work, input devices, HID device, model, LED array, game-mode state, and hardware backlight toggle state.
- Model-specific raw-event functions decode G13, G15, G15 v2, G510, and Z-10 packet layouts.
- LED helpers use feature reports for G13/G15/G510 brightness and macro LED state, with multicolor LED support for RGB backlights.

## Control Flow

Probe sets `HID_QUIRK_INPUT_PER_APP`, parses HID, and checks for an input report with application `0xff000000`. If absent, it falls back to normal HID startup. If present, it allocates driver state and input devices, configures model-specific connect masks, initializes work handlers, starts HID, and tries to disable G-key keyboard emulation through output or feature reports. Failure to disable emulation falls back to generic hid-input by clearing driver data and returning success.

After successful setup, probe reads initial LED state, initializes model-specific input devices, registers input devices, and registers LEDs. G13 creates separate macropad and thumbstick input devices. G15/G15 v2/G510 create a gaming-keys input device with macro keys, macro preset keys, record key, and LCD menu keys; G510 without USB audio also reports headphone and mic mute keys. Z-10 creates only LCD menu keys and LCD backlight.

At runtime, `lg_g15_raw_event()` dispatches by model and report ID/size. Events update input key states, G13 joystick axes, game-mode log state, mute keys, and hardware backlight change notifications. Work items synchronize LED state after hardware brightness/backlight buttons.

## Dependencies

This file depends on HID, input, LED class, multicolor LED class, device-managed allocation, mutex/workqueue primitives, USB HID behavior, and `dt-bindings/leds/common.h`. It relies on `hid_hw_raw_request()`, `hid_hw_output_report()`, `hid_hw_open()`, `hid_hw_close()`, input registration, and LED registration APIs.

## Integration Points

The driver is built with `CONFIG_HID_LOGITECH` and listed as `hid-lg-g15.o` alongside the main Logitech driver. It binds directly through its own `lg_g15_devices[]` table. Integration surfaces are Linux input devices for macro/LCD controls, HID raw access for userspace, and LED class devices with stable names such as `g15::kbd_backlight`, `g15::macro_preset1`, `g13:rgb:kbd_backlight`, and `z-10::lcd_backlight`.

## Risks

The file has many model-specific packet layouts and feature report lengths; wrong report sizes or firmware variants can break probe or event decoding. Failure to disable G-key emulation deliberately falls back, but that can expose duplicate or less useful input behavior. LED state is cached in several paths and partially updated from hardware notifications, so missed raw events can make LED getters stale. G510 backlight behavior has a workaround because the device ignores updates while hardware backlight is off. G13 keybits are manually decoded because they are unaligned, which makes bit index mistakes easy.

## Test and Build Signals

Build coverage comes from `CONFIG_HID_LOGITECH`, plus LED multicolor dependencies in the broader kernel config. Runtime signals include correct fallback when no `0xff000000` application report exists, successful disabling of G-key emulation, registration of the expected model-specific input devices, correct macro/LCD key events in `evtest`, LED class registration and brightness changes, G13 thumbstick ABS reports, G510 game-mode log messages, and no HID errors from feature report get/set paths.
