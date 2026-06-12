# Research: sources/linux/arch/alpha/kernel/err_titan.c

## Purpose
This file implements Titan and Privateer machine-check decoding. It handles Titan CChip/PChip system errors, maps some PCI/AGP faults to dismissable conditions, registers Titan/Regatta-family console-log annotations, and multiplexes Privateer processor/system/environmental frames onto EV6 or Titan decoders.

## Important APIs/Data Structures
- Titan decoders: `titan_parse_c_misc()`, `titan_parse_p_serror()`, `titan_parse_p_perror()`, `titan_parse_p_agperror()`, `titan_parse_p_chip()`.
- Frame aggregators: `titan_process_logout_frame()` and `privateer_process_logout_frame()`.
- Top-level handlers: `titan_machine_check()` and `privateer_machine_check()`.
- Annotation tables `el_titan_annotations[]` plus `titan_subpacket_handler` for Regatta-family console log packets.
- `el_process_regatta_subpacket()`: handler that routes embedded Regatta-family error frames into Privateer/Titan decoding.

## Control Flow
For Titan system correctable or uncorrectable vectors, `titan_machine_check()` synchronizes, rejects non-system vectors by delegating to `ev6_machine_check()`, classifies the logout frame without printing, and only reports if the disposition is not dismissable. Reporting optionally emits detailed verbose decode and then converts any pending machine-check-style Titan interrupt bits into normal interrupts via `titan_dispatch_irqs()`. `titan_process_logout_frame()` interprets the system region as `el_TITAN_sysdata_mcheck` and runs CChip plus both PChip decoders. Privateer paths first inspect `MCHK_Code`: processor-class codes route to `ev6_process_logout_frame()`, system codes route to `titan_process_logout_frame()`, and environmental codes route to `privateer_process_680_frame()`. Registration installs annotation tables and the Regatta-family handler, then also calls `ev6_register_error_handlers()`.

## Dependencies
- Titan hardware definitions from `<asm/core_titan.h>`.
- EV6 decode helpers from `<asm/err_ev6.h>` and `err_ev6.c`.
- Generic error infrastructure from `<asm/err_common.h>` and `"err_impl.h"`.
- IRQ register helpers from `<asm/irq_regs.h>` and interrupt dispatch support from `"proto.h"` (`titan_dispatch_irqs()`).

## Integration Points
- Extends the generic console-data-log registry in `err_common.c` with Titan-specific annotation and handler nodes.
- Reuses EV6 parsing for Privateer processor errors and uses Titan-specific parsing for system errors.
- Converts certain Titan/Privateer machine-check interrupt bits into normal dispatched interrupts after reporting.
- Exported through `err_impl.h` for platform machine-vector setup.

## Risks
- Dismiss rules in `titan_parse_p_perror()` intentionally suppress some master-abort patterns from video BIOS probing; if the heuristic is too broad, real PCI faults disappear.
- The file mixes several platform families (Titan, Regatta, Privateer), increasing the chance of cross-family assumption leakage.
- Error decoding relies on system-region casts to Titan-specific layouts; bad offsets or firmware revisions would misparse frames.
- Some environmental handling is explicitly incomplete (`TODO`) and reports mainly by dumping fields.

## Test/Build Signals
- Build signals: compiles Titan/Privateer handler symbols, annotation tables, and many chipset-specific decode macros.
- Runtime signals: critical system error banners, verbose PChip/CChip decode, Regatta-family subpacket annotations, and dispatched Titan interrupt recovery.
- No local tests exist; validation depends on real machine-check scenarios, console log parsing, and absence of spurious reports during known BIOS/PCI probe patterns.
