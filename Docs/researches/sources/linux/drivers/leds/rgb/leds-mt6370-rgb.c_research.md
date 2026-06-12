# Research: sources/linux/drivers/leds/rgb/leds-mt6370-rgb.c

## Purpose
This platform driver supports the MediaTek/Richtek MT6370/MT6371/MT6372 RGB LED current sinks. It registers either independent ISINK LEDs or virtual multicolor LEDs and supports brightness, blink, and breathing pattern modes.

## Important APIs/Data Structures
`struct mt6370_priv` stores the mutex, parent regmap, allocated regmap fields, variant-specific register fields/ranges/pdata, active LED bitmap, count, and flexible LED array. `struct mt6370_led` uses a union of single `led_classdev` and multicolor `led_classdev_mc`. Variant data includes register fields, linear current/time ranges, PWM frequency tables, and breath register base differences.

## Control Flow
Probe counts child nodes, obtains the parent regmap, reads vendor ID to select MT6370-common or MT6372 mappings, bulk-allocates regmap fields, then parses/registers each child. Multicolor nodes are detected by RGB/MULTI color and parse child channels. Brightness callbacks update current fields and enable bits, disabling channels first to synchronize state. Blink callbacks calculate duty/frequency selectors from requested delays and put channels into PWM mode. Pattern callbacks encode six pattern durations into three bytes and write breath registers before switching to breath mode. Default state for single ISINK LEDs can be on, off, or keep.

## Dependencies
The driver depends on the parent MFD regmap, platform device core, firmware node parsing, LED class, LED multicolor class, regmap fields, linear ranges, mutexes, and unaligned helpers. Kconfig depends on `MFD_MT6370` and selects `LINEAR_RANGES`.

## Integration Points
Child firmware nodes define `reg`, `color`, optional `led-max-microamp`, default state, and multicolor child channels. ISINK4 can be switched from charger indicator mode to software LED control through `F_CHGIND_EN`.

## Risks
`mt6370_gen_breath_pattern()` uses `if (len < P_MAX_PATTERNS && val_len < P_MAX_PATTERNS / 2)`, so one invalid dimension can pass if the other is valid; this condition likely wants logical OR. Multicolor parsing allows `num_color` to grow without explicitly bounding to `MC_CHANNEL_NUM`. Active bitmap management treats virtual multicolor and physical channel use carefully, but duplicate detection depends on correct DT structure. Frequency requests outside the variant table return `-EOPNOTSUPP`.

## Test/Build Signals
Build with MT6370 MFD, regmap fields, linear ranges, and LED multicolor. Runtime tests should cover vendor ID variant selection, ISINK4 charger-indicator handoff, single versus multicolor DT layouts, default-state keep, max current scaling, blink frequency range rejection, six-step breath patterns, and duplicate channel detection.
