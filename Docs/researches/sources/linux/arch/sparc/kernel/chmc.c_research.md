# Research: sources/linux/arch/sparc/kernel/chmc.c

## Purpose
Implements the UltraSPARC-III/IIIi memory-controller driver used to map physical-memory ECC syndromes back to DIMM labels and pins.

## Important APIs/Data Structures
- `struct chmc`, `struct chmc_bank_info`, `struct jbusmc`, and `struct jbusmc_dimm_group` model Safari and JBUS memory-controller topologies.
- `syndrome_to_qword_code()` and `get_pin_and_dimm_str()` translate ECC syndrome positions into pin/DIMM mappings using OF `memory-layout` properties.
- `jbusmc_probe()` and `chmc_probe()` discover controller configuration, while `jbusmc_print_dimm()` and `chmc_print_dimm()` are the DIMM-printer callbacks registered with the memory-controller error-reporting layer.
- `us3mc_init()` selects controller type, registers the DIMM printer, and registers the OF platform driver.

## Control Flow
Init first checks that the platform is a supported UltraSPARC-III family system, identifies whether the controller is Safari or JBUS from the CPU version register, installs the appropriate DIMM-printer callback, and registers the platform driver. Probe paths then read OF properties such as `portid`, `memory-control-register-1`, and `memory-layout`, map controller registers, construct bank or DIMM-group ranges, and add the controller to a global list. At runtime, when an error-reporting path asks for a DIMM string, the callback finds the responsible bank/group for a physical address, translates syndrome bits through the layout tables, and formats a DIMM label plus pin number or a multi-bit-error fallback string.

## Dependencies
Depends on OF/platform infrastructure, SPARC CPU/version identifiers, ASI-based memory-controller register access, memory-controller helper registration (`register_dimm_printer()`), and layout definitions from `<asm/chmctrl.h>` and `<asm/memctrl.h>`.

## Integration Points
This driver is an integration point between hardware ECC/error reporting and human-readable service data. It is enabled in the Makefile under `CONFIG_US3_MC` and plugs into the broader memory-controller diagnostic stack via registered DIMM-printer callbacks.

## Risks
Address-decoding and syndrome-mapping logic are hardware-specific and error-prone. The code has separate Safari and JBUS layouts, global shared controller lists, and direct ASI register access with preemption constraints. Any mistake can misidentify failing DIMMs, undermining field diagnostics.

## Test/Build Signals
Build signal is `chmc.o` under `CONFIG_US3_MC`. Runtime signals include successful platform-driver probe/logging and accurate DIMM/pin strings during ECC error reporting.
