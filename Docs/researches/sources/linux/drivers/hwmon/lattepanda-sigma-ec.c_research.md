# Research: sources/linux/drivers/hwmon/lattepanda-sigma-ec.c

## Purpose
`lattepanda-sigma-ec.c` is a platform hwmon driver for the LattePanda Sigma embedded controller. It reads CPU fan RPM and two temperatures directly from standard ACPI EC I/O ports because the platform firmware disables the ACPI EC device.

## Important APIs and Data Structures
- EC ports are fixed at data `0x62` and command/status `0x66`.
- Command/status constants implement ACPI EC read protocol with `EC_CMD_READ`, input-buffer-full, and output-buffer-full bits.
- Register offsets cover fan RPM high/low bytes, board temperature, CPU temperature, and fan duty.
- Module parameter `force` allows loading on LattePanda Sigma systems with unverified BIOS versions.
- `lps_ec_ops` exposes `.read`, `.read_string`, and `.is_visible` for one fan channel and two temperature channels.

## Control Flow
Module init checks a strict DMI match for vendor, product, and BIOS version `5.27`. If it fails, `force=1` allows a looser vendor/product match. The driver then registers a platform driver and creates a simple platform device.

Probe requests exclusive ownership of EC data and command ports, performs a sanity read from the fan-duty register, and registers hwmon. Low-level reads busy-poll for IBF clear, write the read command, wait again, write the register offset, wait for OBF set, and read the data port. `ec_read_reg16()` reads high, low, then high again and rereads low if the high byte changed to avoid torn fan RPM values. hwmon reads return raw RPM or unsigned 8-bit Celsius temperatures multiplied by 1000. Labels identify `CPU Fan`, `Board Temp`, and `CPU Temp`.

## Dependencies
- DMI matching, platform devices, I/O port resource management, `inb/outb`, `udelay`, and hwmon `with_info`.
- Assumes the kernel ACPI EC subsystem is not active for this system.

## Integration Points
- Driver and hwmon name are `lattepanda_sigma_ec`.
- Strict DMI gate protects the direct-port EC protocol from running on unknown machines.
- Exposes `fan1_input`, `fan1_label`, `temp1_input/label`, and `temp2_input/label`.

## Risks
- Direct EC port I/O is platform- and BIOS-version-specific; the source explicitly notes the map was verified on BIOS 5.27.
- Busy-wait polling can last up to 25 ms per wait on EC errors.
- The driver assumes no concurrent firmware or ACPI EC access because ACPI reports the EC disabled.
- `force=1` can expose wrong registers on unverified BIOS revisions.
- No driver-level locking is used because hwmon callbacks are assumed serialized by the `with_info` API.

## Test and Build Signals
- Build requires x86-style I/O port APIs, DMI, platform, and hwmon support.
- Runtime tests should verify strict and forced DMI paths, region request failure when ports are busy, EC timeout handling, stable 16-bit RPM reads, labels, and temperature unit conversion.
