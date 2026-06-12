# Research: sources/linux/sound/drivers/Kconfig

## Purpose

`Kconfig` defines configuration symbols for generic ALSA sound drivers and shared driver libraries under `sound/drivers`. It controls which virtual devices, MIDI adapters, legacy synthesis libraries, AC97 support, and helper libraries are selectable and which ALSA subsystems they automatically enable.

## Important APIs/Data Structures

- Library symbols include `SND_MPU401_UART`, `SND_OPL3_LIB`, `SND_OPL4_LIB`, `SND_VX_LIB`, and `SND_AC97_CODEC`.
- Sequencer helper symbols `SND_OPL3_LIB_SEQ` and `SND_OPL4_LIB_SEQ` derive from sequencer and library availability.
- `menuconfig SND_DRIVERS` gates the generic sound-device menu.
- Driver symbols include `SND_PCSP`, `SND_DUMMY`, `SND_ALOOP`, `SND_PCMTEST`, `SND_VIRMIDI`, `SND_MTPAV`, `SND_MTS64`, `SND_SERIAL_U16550`, `SND_SERIAL_GENERIC`, `SND_MPU401`, `SND_PORTMAN2X4`, and AC97 power-save options.

## Control Flow

Kconfig evaluation first defines hidden or library-style tristate symbols and their `select` dependencies. If `SND_DRIVERS` is enabled, user-visible generic driver choices become available. Each selectable driver declares hardware or subsystem dependencies, selects required ALSA core facilities, and provides help text describing module names and operational constraints. AC97 power-save options are nested under `SND_AC97_CODEC`.

## Dependencies

- Depends on broader ALSA symbols such as `SND`, `SND_PCM`, `SND_TIMER`, `SND_RAWMIDI`, `SND_HWDEP`, `SND_SEQUENCER`, and sequencer helper modules.
- Hardware/platform dependencies include `X86`, `HIGH_RES_TIMERS`, `INPUT`, `PCSPKR_PLATFORM`, `HAS_IOPORT`, `PARPORT`, `SERIAL_DEV_BUS`, and `OF`.
- AC97 support selects `AC97_BUS` and `SND_VMASTER`.

## Integration Points

- `sources/linux/sound/drivers/Makefile` consumes the symbols to build driver modules and subdirectories.
- `sources/linux/sound/drivers/mpu401/Makefile` consumes `SND_MPU401` and `SND_MPU401_UART`.
- Driver source files rely on selected dependencies: for example `SND_ALOOP` selects `SND_TIMER`, while `SND_DUMMY` selects `SND_PCM`.
- Help text documents module names such as `snd-dummy`, `snd-aloop`, `snd-virmidi`, and `snd-mpu401`.

## Risks

- Incorrect `select` statements can produce link failures if a driver uses a subsystem that is not enabled.
- User-visible choices with direct hardware access, such as PC speaker or serial/MPU MIDI, can conflict with other drivers if loaded unexpectedly.
- Hidden library symbols need to remain synchronized with Makefile object names and users in other sound driver directories.
- Power-save defaults affect runtime codec behavior and need conservative defaults.

## Test/Build Signals

- Kconfig tests should run configuration coverage for built-in, module, and disabled states of generic drivers.
- Build signals include correct module generation for `snd-dummy`, `snd-aloop`, and `snd-mpu401` when selected.
- Dependency tests should verify that unavailable platform dependencies hide unsuitable drivers.
- Menu help and module-name text should stay aligned with Makefile targets.
