# Research: sources/linux/drivers/parisc/led.c

## Purpose
`led.c` drives HP PA-RISC chassis LEDs and LCDs in software. It discovers display hardware through PDC or platform-specific fallbacks, registers LED class devices with default triggers, writes LCD text, and updates shutdown messages through the reboot notifier.

## Important APIs/Data Structures
- `struct pdc_chassis_lcd_info_ret_block` holds PDC-reported LCD/LED model, register addresses, delays, reset commands, and LED command blocks.
- `register_led_driver()` selects the hardware-specific update function and registers platform LED devices.
- `lcd_print()` stores and optionally flushes LCD text.
- `led_ASP_driver()`, `led_LASI_driver()`, and `led_LCD_driver()` write ASP shift-register, LASI byte, or LCD-command based LEDs.
- `struct hppa_led`, `struct led_type`, and `struct hppa_drvdata` bridge platform LEDs into the LED class.

## Control Flow
`early_led_init()` seeds the LCD text with the kernel release, handles KittyHawk fallback models, otherwise queries `pdc_chassis_info()`, validates the returned model and payload size, then calls `register_led_driver()`. That function initializes global register/model state, picks an update function, registers the platform LED driver, and registers a reboot notifier. Later `startup_leds()` registers the platform device and memory regions. LED brightness changes call `set_led()`, update the cached bitmap, and invoke the selected hardware writer. Reboot/halt/poweroff events call `lcd_print()` with final status text.

## Dependencies
The driver depends on PA-RISC PDC chassis calls, GSC byte writes, CPU model/version data, Linux LED class, platform devices/drivers, reboot notifiers, resource reservation, and `running_on_qemu` detection.

## Integration Points
`lasi.c` can call `register_led_driver()` when LASI-specific LED registers are discovered outside PDC. Generic LED triggers drive the eight registered `platform-*` LEDs. `power.c` calls `lcd_print()` to display shutdown progress. Memory regions are requested after bus device initialization for visibility.

## Risks
The driver uses global state for one chassis display and rejects later registrations. Early writes happen before normal resource registration. LCD operations are synchronous udelay-based MMIO writes and assume PDC-provided timing is valid. QEMU intentionally suppresses LED registration, which affects tests expecting LED class devices.

## Test/Build Signals
Runtime signals include PDC or KittyHawk detection logs, `/sys/class/leds/platform-*` devices with heartbeat/disk/network/panic triggers, visible LCD boot/shutdown text, and requested `lcd_cmd`, `lcd_data`, or `led_data` memory regions. Build coverage should include with and without chassis LCD/LED platform discovery through LASI.
