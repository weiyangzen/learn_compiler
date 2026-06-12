# Research: sources/linux/drivers/char/toshiba.c

## Purpose
Implements a legacy Toshiba laptop SMM interface, exposing a misc device for controlled SCI/SMM calls and a procfs status line describing machine ID, SCI version, BIOS metadata, and Fn-key status.

## Important APIs/Data Structures
- `tosh_smm()`: exported inline-assembly gateway that enters Toshiba System Management Mode and exchanges register state through `SMMRegisters`.
- `tosh_ioctl()`: validated user entry point for `TOSH_SMM`.
- `tosh_emulate_fan()`: special-case emulation for fan control on two older laptop IDs.
- `tosh_probe()`: BIOS signature check, SCI support detection, machine ID derivation, BIOS version/date parsing, and fan-emulation decision.
- `proc_toshiba_show()`: procfs status formatter.

## Control Flow
- `toshiba_init()` calls `tosh_probe()`, chooses the Fn-status port if not specified, registers the misc device, and creates `/proc/toshiba`.
- Probe maps the BIOS ROM window, checks for the `"TOSHIBA"` signature, uses `tosh_smm()` to verify SCI support, derives `tosh_id`, `tosh_sci`, BIOS version/date, and marks whether fan emulation is required.
- `tosh_ioctl()` copies a full `SMMRegisters` struct from userspace, only accepts `TOSH_SMM`, blocks HCI memory/PCI access subcommands above a threshold, serializes SMM entry with `tosh_mutex`, optionally emulates fan calls, invokes `tosh_smm()`, and copies the result back.
- Exit removes procfs and deregisters the misc device.

## Dependencies
- Depends on x86-specific port I/O, BIOS ROM mapping, Toshiba firmware behavior, and definitions from `linux/toshiba.h`.
- Procfs reporting is conditional on `CONFIG_PROC_FS`.

## Integration Points
- Exports `tosh_smm()` for other kernel code needing raw Toshiba SMM access.
- User ABI is `/dev/toshiba` plus the `TOSH_SMM` ioctl; `/proc/toshiba` is a read-only status integration point.

## Risks
- This file directly enters vendor SMM and explicitly warns that modifications can render hardware unusable.
- The ioctl path intentionally blocks some memory/PCI HCI calls, but the remaining allowed firmware surface is still privileged and fragile.
- Hardware can reportedly close the SCI interface asynchronously, so calls can fail at any time.

## Test/Build Signals
- Registered by `module_init(toshiba_init)`.
- Successful probe depends on BIOS contents and SMM behavior, making the driver highly platform-specific.
- No dedicated tests are present; the BIOS signature check and SCI probe are the main runtime validation steps.
