# Research: sources/linux/include/linux/mfd/idt8a340_reg.h

## Purpose
This header defines the register map for Renesas/IDT 8A340 timing devices. It covers page access, hardware revision, DPLLs, inputs, reference monitors, GPIOs, outputs, TOD blocks, PWM encoder/decoder blocks, EEPROM/OTP, and version-specific V520 address changes.

## Important APIs/Data Structures
The file exports register base and offset macros, bit masks for GPIO, DPLL mode/status, output control, TOD config/read/write commands, sync controls, and revision fields. Enums define PLL modes, manual references, hardware and SCSR TOD trigger selections, DPLL states, and TOD write types.

## Control Flow
There is no executable code. A timing driver combines base macros with offsets, selects version-specific `*_V520` addresses when needed, configures DPLL/reference/output blocks, and triggers or reads TOD operations.

## Dependencies
The header uses `BIT()` and raw integer constants and expects consumers to provide the bitops definitions. It intentionally contains no bus-specific API.

## Integration Points
It integrates with PTP, DPLL, GPIO, and clock-output drivers that manage IDT timing hardware. Page and register constants are consumed by low-level read/write helpers elsewhere.

## Risks
The register map is broad and version-sensitive; using non-V520 addresses on V520 firmware or hardware can misconfigure unrelated blocks. Several enum names overlap other IDT timing headers, which can create compile conflicts if included together.

## Test/Build Signals
Build signals include no enum or macro conflicts in the target driver. Runtime signals include valid revision reads, correct DPLL lock-state decoding, successful TOD trigger/readback, and output divider changes matching expected frequencies.
