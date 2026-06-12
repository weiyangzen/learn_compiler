# Research: sources/linux/drivers/media/pci/ivtv/ivtv-cards.h

## Purpose
`ivtv-cards.h` defines the board-description contract for ivtv. It names supported card IDs, PCI vendor/subsystem IDs, hardware component bitmasks, input/output constants, capability aliases, GPIO descriptor structs, tuner descriptors, and the `struct ivtv_card` layout consumed by probe, I2C, GPIO, routing, and V4L2 enumeration code.

## Important APIs/Data Structures
- Card ID macros from `IVTV_CARD_PVR_250` through `IVTV_CARD_KIKYOU`, plus variant IDs such as `IVTV_CARD_PVR_350_V1`, identify entries in `ivtv_card_list[]`.
- `enum ivtv_hw_bits` and `IVTV_HW_*` bit macros encode available hardware blocks: decoders, encoders, tuners, audio chips, EEPROM, GPIO, and IR receivers.
- `IVTV_HW_IR_ANY` groups all supported IR receiver hardware bits.
- Input constants classify V4L2-facing video and audio inputs, while hardware constants encode chip-facing routing selectors.
- `struct ivtv_card_video_input`, `struct ivtv_card_audio_input`, `struct ivtv_card_output`, and `struct ivtv_card_pci_info` describe board topology and PCI matching.
- GPIO helper structs (`ivtv_gpio_init`, `ivtv_gpio_video_input`, `ivtv_gpio_audio_input`, `ivtv_gpio_audio_mute`, `ivtv_gpio_audio_mode`, `ivtv_gpio_audio_freq`, `ivtv_gpio_audio_detect`) define mask/value programming for GPIO-backed controls.
- `struct ivtv_card` is the central descriptor tying name, capabilities, hardware masks, inputs, outputs, GPIO, tuners, I2C addresses, and PCI IDs together.
- Public prototypes expose card lookup and V4L2 enumeration helpers.

## Control Flow
This header has no executable control flow. Its values drive control flow elsewhere: `ivtv-driver.c` switches on card IDs and checks capabilities, `ivtv_i2c_register()` maps `IVTV_HW_*` bits to subdevice creation, `ivtv_gpio_init()` registers a GPIO subdevice only when GPIO init data exists, and ioctl enumeration paths call the helper prototypes declared here.

## Dependencies
The header depends on V4L2 capability, standard, input/output, and tuner definitions that are made visible through `ivtv-driver.h` inclusion patterns. It also forward-references `struct ivtv` through function prototypes. The no-gap requirement on `enum ivtv_hw_bits` is coupled to the parallel arrays in `ivtv-i2c.c`.

## Integration Points
- Static descriptors in `ivtv-cards.c` must match the struct shapes and max array sizes defined here.
- Probe code uses `IVTV_CARD_LAST`, card IDs, PCI IDs, and `struct ivtv_card`.
- I2C registration relies on hardware bit positions staying aligned with `hw_addrs[]` and `hw_devicenames[]`.
- GPIO code relies on GPIO mask structs to implement V4L2 subdev operations.
- Routing and V4L2 enumeration code relies on input/output constants and helper function declarations.

## Risks
Changing enum ordering breaks I2C hardware array alignment. Adding a card without updating `IVTV_CARD_LAST`, the list order, or variant-card placement can desynchronize module parameter card numbers. Increasing hardware bits beyond storage assumptions would require auditing `u32` bitmasks. The fixed max input, audio input, and tuner counts require every descriptor to be terminated by zeroed entries or fully populated safely.

## Test/Build Signals
Compile-time signals include struct initializer failures, undefined capability or tuner constants, and mismatched prototypes. Runtime signals include correct probe matching, subdevice masks, input enumeration, and routing behavior. A useful validation is checking that every `IVTV_HW_BIT_*` index has a corresponding name/address entry in `ivtv-i2c.c`.
