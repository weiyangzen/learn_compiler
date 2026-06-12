# Research: sources/linux/sound/hda/codecs/realtek/realtek.h

## Purpose
This header defines the shared Realtek HDA codec interface used by the per-codec Realtek drivers and `realtek.c`. It gathers the required Linux, ALSA HDA, generic parser, jack, beep, and side-codec component includes, defines shared Realtek state, and declares common helper and fixup APIs.

## Important APIs/Data Structures
The central structure is `struct alc_spec`, which embeds `struct hda_gen_spec` at the head and adds Realtek-specific SKU data, GPIO state, mute and micmute LED state, coefficient LED descriptors, coefficient mutex, headset pins and mode state, init/power/shutup hooks, amp and PLL settings, codec variant flags, keyboard mute state, and side-codec component parent state. Other important definitions are `struct alc_customize_define`, `struct alc_coef_led`, `struct coef_fw`, coefficient macros such as `WRITE_COEF()` and `UPDATE_COEF()`, headset mode/type enums, init mode enums, and function prototypes for common helpers.

## Control Flow
Per-codec drivers include this header, allocate `struct alc_spec` through `alc_alloc_spec()`, set selected fields, call `alc_pre_init()`, and then use declared helper functions during probe, init, build, suspend/resume, and fixup phases. The header also defines the inline coefficient guard hooks that power up the codec, lock `spec->coef_mutex`, unlock it, and power the codec back down.

## Dependencies
The header depends on Linux ACPI, DMI, PCI, I2C, SPI, input, LED, cleanup guard, and module headers, plus ALSA HDA core headers and local HDA helper headers. It includes `../generic.h` and `../side-codecs/hda_component.h`, making Realtek codec state aware of the side-codec component binding layer.

## Integration Points
This is the contract between Realtek codec modules such as `alc662.c`, `alc880.c`, and `alc882.c` and the shared implementation in `realtek.c`. It exposes namespace-exported helpers for coefficient programming, GPIO fixups, SKU parsing, auto config, beep setup, headset mode, LED hooks, dual-codec handling, and device-specific shared fixups.

## Risks
`struct alc_spec` begins with `struct hda_gen_spec`; generic helper code assumes that layout. Many fields are phase-sensitive, such as parse flags used before auto parsing, hooks called during init/suspend, and LED state tied to control creation. The coefficient guard assumes `codec->spec` is a valid `struct alc_spec`; using coefficient helpers before allocation would be unsafe.

## Test/Build Signals
Build signals include successful inclusion from all Realtek codec drivers under different Kconfig combinations, especially with optional beep and component support. Runtime signals are indirect: correct spec allocation, parser behavior, coefficient locking, GPIO LED control, headset mode updates, and side-codec component binding all confirm that the shared declarations and layout match the implementation.
