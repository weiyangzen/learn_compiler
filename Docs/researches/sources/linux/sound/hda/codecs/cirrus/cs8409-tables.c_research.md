# Research: sources/linux/sound/hda/codecs/cirrus/cs8409-tables.c

## Purpose

This file supplies the static data tables for the CS8409 HDA bridge driver. It exports CS42L42 mixer templates, fixed-rate PCM stream descriptors, CS8409 and CS42L42 initialization sequences, board pin configurations, CS8409 coefficient programming tables, side-codec descriptors, PCI/model quirk maps, and fixup dispatch tables consumed by `cs8409.c`.

## Important APIs/Data Structures

- Exported mixer templates: `cs42l42_dac_volume_mixer` and `cs42l42_adc_volume_mixer`.
- Fixed-rate streams: `cs42l42_48k_pcm_analog_playback` and `cs42l42_48k_pcm_analog_capture`.
- Init verb arrays: `cs8409_cs42l42_init_verbs`, `dolphin_init_verbs`, and `cs8409_cdb35l56_four_init_verbs`.
- Pin tables: `cs8409_cs42l42_pincfgs`, `cs8409_cs42l42_pincfgs_no_dmic`, `dolphin_pincfgs`, and `cs8409_cdb35l56_four_pincfgs`.
- CS42L42 I2C init arrays: `cs42l42_init_reg_seq`, `dolphin_c0_init_reg_seq`, and `dolphin_c1_init_reg_seq`.
- CS8409 coefficient arrays: `cs8409_cs42l42_hw_cfg`, `cs8409_cs42l42_bullseye_atn`, `dolphin_hw_cfg`, and `cs8409_cdb35l56_four_hw_cfg`.
- Side-codec instances: `cs8409_cs42l42_codec`, `dolphin_cs42l42_0`, and `dolphin_cs42l42_1`.
- Quirk and fixup exports: `cs8409_fixup_tbl`, `cs8409_models`, and `cs8409_fixups`.

## Control Flow

This file has no active control flow beyond static initialization. Runtime code in `cs8409.c` iterates null-terminated verb and coefficient arrays, bulk-writes I2C sequences by `ARRAY_SIZE`, installs mixer templates into the generic HDA control list, and picks fixups through `snd_hda_pick_fixup()` using the exported quirk/model/fixup tables.

## Dependencies

- Includes `cs8409.h`, which provides constants, structures, function prototypes, and extern declarations.
- Uses ALSA HDA and TLV macros indirectly through the header, including `DECLARE_TLV_DB_SCALE`, `HDA_COMPOSE_AMP_VAL_OFS`, `SND_PCI_QUIRK`, and `HDA_FIXUP_*` data types.
- Depends on CS42L42 register definitions from `<sound/cs42l42.h>` via `cs8409.h`.

## Integration Points

- Linked into `snd-hda-codec-cs8409.o` by the Cirrus Makefile.
- `cs8409.c` consumes the side-codec descriptors during Bullseye/Warlock/Cyborg/Odin and Dolphin fixups.
- The CDB35L56 path consumes the CDB pin and coefficient tables while `cs8409.c` performs ACPI/component discovery.
- The quirk table maps many Dell subsystem IDs to CS8409 board classes; the fixup table then chains pin fixups into functional fixups.

## Risks

- Table data is hardware-programming data; incorrect coefficients can break clocks, ASP routing, DMIC setup, GPIO wake, I2C speed, EQ attenuation, or side-codec power sequencing.
- `sub_codec` objects are mutable globals whose `codec`, jack state, suspension state, and page cache are modified at runtime; sharing assumptions rely on one driver instance per descriptor context.
- Dolphin has two CS42L42 codecs with different I2C addresses and audio slot maps; swapping C0/C1 sequences would misroute headphone, line-out, or microphone paths.
- Quirk coverage is broad and Dell-specific. A wrong subsystem mapping will select an incompatible pinout and power sequence.
- The mixer `private_value` encodes NID, channels, codec index, direction, and volume offset; mistakes surface as controls writing the wrong side codec or volume register.

## Test/Build Signals

- Link success with `cs8409.c` verifies all externs declared in `cs8409.h` are defined.
- Runtime validation should cover fixup selection by model name and PCI SSID, Bullseye/Warlock/Cyborg/Odin CS42L42 init, Dolphin dual-codec init, and CDB35L56 component setup.
- Audio tests should confirm 48 kHz-only PCM constraints, DAC/ADC mixer behavior, jack reporting, speaker switch behavior, and suspend/resume with side-codec reinitialization.
