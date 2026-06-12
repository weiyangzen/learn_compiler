# Research: sources/linux/arch/alpha/kernel/err_marvel.c

## Purpose
This file implements Marvel-specific system-event and I/O-machine-check handling on top of EV7 logout frames. Its main job is to locate the relevant IO7 error source, decode Marvel-specific port and fabric error registers, dismiss known benign probe-induced faults, and report actionable system events.

## Important APIs/Data Structures
- `marvel_process_680_frame()`: classifies environmental/system-event packets.
- `marvel_find_io7_with_error()`: scans all IO7 instances, snapshots the one with valid error bits into an `ev7_pal_io_subpacket`, and acknowledges the associated hardware error registers.
- `marvel_process_io_error()` / `marvel_process_logout_frame()`: classify and optionally print Marvel I/O or logout-frame errors.
- `marvel_machine_check()`: top-level vector dispatcher for Marvel-specific event/error vectors.
- Verbose decode helpers such as `marvel_print_po7_err_sum()`, `marvel_print_pox_err()`, and related bitfield printers.
- Uses `ev7_lf_subpackets` as the working collection object for EV7/Marvel logout analysis.

## Control Flow
`marvel_machine_check()` first synchronizes the CPU, then selects a frame processor based on the vector: system events use `marvel_process_680_frame()`, while correctable and uncorrectable system machine checks use `marvel_process_logout_frame()`. It collects EV7 subpackets via `ev7_collect_logout_frame_subpackets()`, supplies a scratch IO packet if the PAL frame did not include one, assigns a default IO PID, and classifies the frame without printing. Dismissable frames are ignored. Reportable frames print a critical banner, timestamp, and decoded content. Unknown frames fall back to generic subpacket dumping. I/O error handling can replace or populate the IO subpacket by scanning live IO7 hardware, then acknowledges per-port and port-7 errors after snapshotting them.

## Dependencies
- Marvel and IO7 hardware definitions from `<asm/core_marvel.h>` and `<asm/console.h>`.
- EV7 common packet types from `<asm/err_ev7.h>` and generic parser helpers from `"err_impl.h"`.
- Iteration helpers such as `marvel_next_io7()` and platform state from `"proto.h"`.
- Generic EV7 parser/collector from `err_ev7.c`.

## Integration Points
- Delegates unsupported vectors back to `ev7_machine_check()`.
- Uses `err_common.c` printing helpers indirectly through EV7 packet parsing.
- Touches live IO7 CSR blocks and acknowledges errors, so it is part of the hardware recovery path, not just reporting.
- `marvel_register_error_handlers()` simply chains to EV7 registration, indicating Marvel reuses the EV7 PAL packet taxonomy.

## Risks
- `marvel_find_io7_with_error()` mutates live hardware state while constructing a synthetic IO packet; ordering bugs here could lose evidence or fail to clear latched errors.
- The code intentionally dismisses specific split-completion/config-space probe failures as normal, so an over-broad pattern would hide real faults.
- Some reporting is compiled only under `CONFIG_VERBOSE_MCHECK`; without it, classification still happens but forensic detail is limited.
- The logic assumes one IO7 with a valid top-level error is sufficient for diagnosis, which may underrepresent simultaneous multi-IO7 failures.

## Test/Build Signals
- Build signals: depends on Marvel/EV7/IO7 structure definitions and compiles a large set of register decode macros.
- Runtime signals: critical banners such as `"System Event"` or `"System Uncorrectable Error"`, timestamp printing, and detailed IO7/port decode output under verbose mode.
- No local tests exist; real validation is successful handling of Marvel environmental events, bridge-probe dismissals, and correct clearing/reporting of IO7 errors.
