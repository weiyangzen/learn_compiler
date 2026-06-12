# Research: sources/linux/drivers/acpi/acpica/hwacpi.c

## Purpose
Implements low-level ACPI/legacy mode transitions and mode detection using FADT-provided hardware registers. It is the hardware-mode gate for classic, non-reduced ACPI platforms.

## Important APIs/Data Structures
- `acpi_hw_set_mode`
- `acpi_hw_get_mode`
- Global inputs come from `acpi_gbl_reduced_hardware` and the FADT fields `smi_command`, `acpi_enable`, and `acpi_disable`.
- Hardware access uses `acpi_hw_write_port` and `acpi_read_bit_register(ACPI_BITREG_SCI_ENABLE, ...)`.

## Control Flow
The file is compiled only when `!ACPI_REDUCED_HARDWARE`. `acpi_hw_set_mode` first short-circuits reduced-hardware systems, then validates that the FADT exposes a usable `SMI_CMD` port and at least one enable/disable command. It writes the chosen command byte to the SMI command port based on the requested target mode and propagates any hardware-write failure. `acpi_hw_get_mode` follows similar reduced-hardware and missing-`SMI_CMD` shortcuts, then reads the SCI enable bit and returns ACPI mode when set and legacy mode otherwise.

## Dependencies
Includes only `accommon.h`, but relies on FADT globals and low-level register/port access routines defined elsewhere in ACPICA.

## Integration Points
This file is used during ACPI initialization, shutdown, or firmware-mode transitions. It bridges ACPICA policy decisions to the SMI command interface defined by firmware.

## Risks
Mode-transition support is entirely firmware-defined, and the code deliberately treats some missing FADT fields as “nothing to do” rather than hard failures. Incorrect assumptions about reduced-hardware or SCI enable semantics would affect global ACPI bring-up behavior.

## Test/Build Signals
The main build signal is the `!ACPI_REDUCED_HARDWARE` conditional. Runtime signals are explicit error/exception logs for missing `SMI_CMD`, unsupported transitions, or failed command-port writes. Coverage should include reduced-hardware systems, missing-command FADTs, successful enable/disable paths, and SCI bit reads.
