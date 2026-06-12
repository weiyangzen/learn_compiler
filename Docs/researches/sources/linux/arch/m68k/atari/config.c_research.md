# Research: sources/linux/arch/m68k/atari/config.c

## Purpose
Primary Atari machine-setup file covering bootinfo parsing, hardware detection, machine-hook installation, reset logic, memory/VME setup, and platform-device registration.

## Important APIs/Data Structures
Important globals are `atari_mch_cookie`, `atari_mch_type`, `atari_hw_present`, `atari_switches`, and `atari_rtc_year_offset`. Main functions include `atari_parse_bootinfo()`, `atari_switches_setup()`, `config_atari()`, `atari_reset()`, `atari_get_model()`, `atari_get_hardware_list()`, and `atari_platform_init()`.

## Control Flow
Bootinfo parsing records machine identifiers. Early `switches=` parsing toggles ACIA and sound-line behavior. `config_atari()` installs machine hooks, applies user-requested switch states, probes a wide range of Atari peripherals by live register access, initializes ST-RAM management, sets up a VME transparent-translation mapping, and determines RTC year offset from TOS version. Later `atari_platform_init()` conditionally registers EtherNAT, EtherNEC/NetUSBee, SCSI, and Falcon IDE platform devices.

## Dependencies
Depends on Atari bootinfo tags, heavy use of `asm/atarihw.h`, IRQ and ST-RAM helpers, platform-device core, and optional USB/network/SCSI support.

## Integration Points
This is the central Atari integration layer. It binds hardware discovery to `mach_*` callbacks, exposes `/proc/hardware` content, and bridges legacy board logic into the generic driver model.

## Risks
Hardware probing performs live reads and writes to many candidate register blocks, so mis-detection can have side effects. Reset logic manually disables translation and is CPU-model-sensitive. Platform-device registration includes several optional adapters and address windows that are easy to regress.

## Test/Build Signals
Built for all Atari kernels. Validation includes correct machine identification, stable boot across ST/STE/TT/Falcon/Medusa variants, working reboot, correct `/proc/hardware`, and successful optional device registration.
