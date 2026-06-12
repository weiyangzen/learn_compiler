# Research: sources/linux/sound/pci/Kconfig

## Purpose

`sound/pci/Kconfig` defines the ALSA PCI sound-device configuration menu. It exposes a broad set of PCI audio controller and sound-card driver symbols, their architecture/I/O/DMA dependencies, and selected ALSA helper subsystems such as PCM, AC97, MPU401, OPL3, firmware loading, raw MIDI, sequencer helpers, and hardware-dependent interfaces.

## Important APIs and Data Structures

- `menuconfig SND_PCI`: top-level boolean menu dependent on `PCI`, defaulting to enabled when PCI is available.
- Driver symbols include AC97 controllers (`SND_INTEL8X0`, `SND_ATIIXP`, `SND_VIA82XX`, modem variants), legacy PCI chips (`SND_ALS300`, `SND_ES1938`, `SND_FM801`, `SND_SONICVIBES`), professional cards (`SND_HDSP`, `SND_HDSPM`, `SND_MIXART`, `SND_PCXHR`, `SND_RME32`, `SND_RME96`, `SND_RME9652`), and many subdirectory-backed families.
- Feature symbols include `SND_BT87X_OVERCLOCK`, `SND_CS46XX_NEW_DSP`, `SND_EMU10K1_SEQ`, `SND_ES1968_INPUT`, `SND_ES1968_RADIO`, `SND_FM801_TEA575X_BOOL`, and `SND_MAESTRO3_INPUT`.
- Many options `select SND_AC97_CODEC`, connecting this menu to the AC97 codec module in `sound/pci/ac97`.

## Control Flow

Kconfig first gates the whole menu on `PCI`. When `SND_PCI` is enabled, each nested driver symbol appears if its own dependencies are satisfied. Selecting a driver pulls in helper components through `select` statements. Some feature options appear only under their parent driver and additional subsystem dependencies, such as input or media radio support.

## Dependencies

The file depends on Kconfig symbols for PCI, architecture support, DMA zones, ISA DMA API, I/O port availability, firmware loading, input, media, video, and ALSA library components. Several drivers add `HAS_IOPORT`, `ZONE_DMA`, `X86`, `X86_32`, `MIPS`, or `COMPILE_TEST` constraints.

## Integration Points

The symbols defined here feed `sound/pci/Makefile` and several subdirectory Makefiles. `SND_AC97_CODEC` selected by many drivers feeds `sound/pci/ac97/Makefile`, which builds the AC97 codec support used by controller drivers. Documentation references point users to card-specific files outside this subset.

## Risks

Mis-specified dependencies can create build failures on architectures lacking I/O port or DMA APIs. `select` can force helper code without ensuring all lower-level prerequisites unless dependencies are carefully maintained. Some options note hardware conflicts or experimental/incomplete support, such as `SND_SE6X` PCI ID conflicts and selected Xonar support gaps. The Makefile in this subset directly lists only some symbols; many others rely on subdirectory descent rules.

## Test/Build Signals

Build signals include `olddefconfig` resolving dependencies without warnings, representative `=m` builds producing expected `snd-*` modules, AC97-using drivers selecting `CONFIG_SND_AC97_CODEC`, and architecture-specific configurations hiding unsupported options. Runtime signals are indirect and belong to the selected drivers rather than this Kconfig file.
