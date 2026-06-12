# Research: sources/linux/sound/soc/codecs/rt700-sdw.h

## Purpose
`rt700-sdw.h` provides the RT700 SoundWire regmap default table used by the cached translated regmap in `rt700-sdw.c`. It captures reset/default values for SoundWire-visible codec registers, HDA verb registers, gain registers, and private indexed registers.

## Important APIs and Data Structures
- `rt700_reg_defaults[]` is a static `struct reg_default` array consumed by `rt700_regmap`.
- Defaults include base register windows, SoundWire/HDA readback and debug addresses, DAC/ADC/amp gain verbs, stream/control registers, and private indexed addresses such as `0x75201a`, `0x752045`, `0x752048`, `0x75204a`, and `0x75206b`.
- The header only defines data; it does not declare functions.

## Control Flow
- There is no executable control flow in this header.
- At bus probe, `rt700-sdw.c` passes this array into `devm_regmap_init()` through `rt700_regmap`.
- During suspend/resume, regcache uses these defaults to distinguish default from dirty cached values and to decide what needs synchronization.

## Dependencies
- The header relies on `struct reg_default`, so it must be included from a file that has regmap definitions available.
- It is tightly coupled to `rt700_readable_register()`, `rt700_volatile_register()`, and the custom register translation logic in `rt700-sdw.c`.

## Integration Points
- `rt700-sdw.c` includes this header and uses the table in `rt700_regmap`.
- The cached defaults integrate indirectly with `rt700.c` controls and DAPM paths because those code paths write/read the translated registers cached by this regmap.

## Risks
- Duplicate entries or incorrect defaults can cause regcache to suppress writes that hardware actually needs, or sync values that should remain volatile.
- Adding a default without adding the register to the readable range in `rt700-sdw.c` can make the cache table inconsistent with regmap access policy.
- Removing private or gain defaults can affect resume behavior after cache-only suspend.

## Test and Build Signals
- Build validation catches missing `struct reg_default` context or malformed initializers.
- Runtime validation should compare post-resume audio controls, stream format registers, jack-related private registers, and gain/mute controls against expected hardware state.
- Regcache debug or trace output is useful when modifying this table, especially across runtime suspend/resume.
