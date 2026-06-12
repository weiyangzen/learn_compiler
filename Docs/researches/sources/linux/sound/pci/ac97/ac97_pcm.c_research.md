# Research: sources/linux/sound/pci/ac97/ac97_pcm.c

## Purpose

`ac97_pcm.c` provides the AC'97 PCM slot and sample-rate management layer. It maps requested ALSA PCM streams to AC-link slots across up to four codecs, programs DAC/ADC/SPDIF sample-rate registers, tracks slot ownership, and exports helper APIs used by PCI controller drivers.

## Important APIs/Data Structures

- `rate_reg_tables` maps playback slots 3 through 11 to AC'97 rate registers for normal and double-rate layouts.
- `rate_cregs` maps capture slots to ADC rate registers.
- `get_slot_reg()` returns the register or pseudo-register associated with a PCM slot.
- `set_spdif_rate()` validates and programs AC'97 SPDIF sample-rate bits, including Cirrus-specific handling through `AC97_CSR_SPDIF`.
- Exported APIs:
  - `snd_ac97_set_rate()`
  - `snd_ac97_pcm_assign()`
  - `snd_ac97_pcm_open()`
  - `snd_ac97_pcm_close()`
  - `snd_ac97_pcm_double_rate_rules()`
- The core data structure is `struct ac97_pcm`, especially `r[0]` and `r[1]` for normal and double-rate slot assignments, `rslots[]`, `codec[]`, `rate_table[]`, `rates`, `aslots`, and `cur_dbl`.
- `bus->used_slots[stream][codec]` is the shared runtime lock map for allocated AC-link slots.

## Control Flow

`snd_ac97_pcm_assign()` is called by a controller driver with desired PCM definitions. It allocates a copied PCM table, discovers available playback/capture slots per codec, handles AMAP/rev2.2 slot routing, subtracts already-consumed exclusive slots, calculates rate intersections, and stores the result on the AC'97 bus.

`snd_ac97_pcm_open()` validates requested slots, locks them under `bus_lock`, selects normal or double-rate configuration based on the requested rate, programs SPDIF if requested, then sets each needed codec rate register through `snd_ac97_set_rate()`. On failure it calls `snd_ac97_pcm_close()` to undo slot locks.

`snd_ac97_pcm_close()` releases active slots and, under power-save builds, decrements power use for the affected rate registers.

`snd_ac97_set_rate()` validates VRA/VRM/DRA capability constraints, converts the requested rate by the bus clock, updates DRA and double-rate slot-selection bits when needed, and writes the relevant AC'97 register.

`snd_ac97_pcm_double_rate_rules()` installs ALSA hardware rules so double-rate playback is restricted to two channels.

## Dependencies

- Uses Linux allocation and locking helpers plus ALSA PCM/control headers.
- Depends on `sound/ac97_codec.h`, `sound/asoundef.h`, `ac97_id.h`, and `ac97_local.h` for register constants, codec capabilities, bus structures, and IEC958 status bits.
- Calls generic AC'97 helpers such as `snd_ac97_update_power()`, `snd_ac97_update_bits()`, `snd_ac97_update()`, `snd_ac97_read()`, and `snd_ac97_write_cache()`.
- Uses ALSA PCM constraint helpers: `snd_pcm_hw_rule_add()`, `snd_interval_refine()`, and `hw_param_interval()`.

## Integration Points

- PCI AC'97 controller drivers call `snd_ac97_pcm_assign()` during setup after creating the AC'97 bus/codecs.
- PCM open/close paths in controller drivers call `snd_ac97_pcm_open()` and `snd_ac97_pcm_close()` to coordinate AC-link slot allocation with hardware DMA startup.
- `snd_ac97_set_rate()` can be used independently by drivers that need to program a codec rate register.
- SPDIF programming updates `ac97->spdif_status`, integrating with ALSA IEC958 control state.

## Risks

- Slot arithmetic is bitmask-heavy. A wrong slot mask can allocate the wrong AC-link slots or collide with another stream.
- `snd_ac97_pcm_open()` computes `1 << (reg - AC97_PCM_FRONT_DAC_RATE)` for duplicate-register tracking. The pseudo SPDIF register path depends on register values staying compatible with that bit operation.
- AMAP/rev2.2 emulation mutates cached `AC97_EXTENDED_ID`; incorrect codec address assumptions can affect downstream slot routing.
- Double-rate support is limited to front DAC playback and two channels. Callers must install the provided ALSA constraints when exposing double-rate modes.
- SPDIF rate support differs by codec; unsupported rates intentionally disable SPDIF output before returning `-EINVAL`.

## Test/Build Signals

- Build signal is successful compilation with exported symbols available to AC'97 controller drivers.
- Unit-level runtime signal is `snd_ac97_pcm_assign()` producing nonzero slots and expected rate masks for representative playback, capture, SPDIF, exclusive, and nonexclusive PCM definitions.
- PCM functional signal is open/close returning zero, programming expected rate registers, and releasing `bus->used_slots`.
- Double-rate signal is ALSA hw_params rejecting more than two channels above 48 kHz.
- SPDIF signal is accepted 32/44.1/48 kHz behavior matching codec flags and `ac97->rates[AC97_RATES_SPDIF]`.
