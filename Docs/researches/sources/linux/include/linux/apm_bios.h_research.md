# Research: sources/linux/include/linux/apm_bios.h

## Purpose
This header defines kernel-side APM BIOS constants and persistent state used by legacy APM support, layering additional kernel definitions on top of the UAPI APM BIOS header.

## Important APIs and Data Structures
It defines APM code/data segment selectors `APM_CS`, `APM_CS_16`, and `APM_DS`, installation capability flags, and `struct apm_info`, which stores BIOS data, connection version, known broken-status quirks, interrupt/idling policy flags, real-mode power-off preference, and disabled state. It enumerates BIOS function codes from installation check through timers and power-state operations. The external global `apm_info` holds persistent APM state. `APM_DEVICE_BALL` selects the correct all-devices ID depending on connection version.

## Control Flow
The header has macro-level flow only: `APM_DEVICE_BALL` branches on `apm_info.connection_version`. Real APM BIOS calls use the function codes and segment selectors declared here.

## Dependencies
It includes `uapi/linux/apm_bios.h` for public APM types and constants. Segment selector macros depend on `GDT_ENTRY_APMBIOS_BASE` being provided by the relevant architecture context.

## Integration Points
The file integrates legacy x86 APM BIOS code, setup code that populates `apm_info`, and APM emulation or power-off paths that still speak APM function codes.

## Risks
APM BIOS support is legacy firmware code with many platform quirks represented as flags. Incorrect segment selector assumptions or function-code use can break BIOS calls. `APM_DEVICE_BALL` depends on a global runtime version, so callers must ensure `apm_info` has been initialized.

## Test and Build Signals
Build signals are x86/APM configurations that include BIOS call support. Runtime validation requires legacy hardware or emulation: installation check, connection setup, power status, idle/busy calls, and power-off behavior should match firmware expectations.
