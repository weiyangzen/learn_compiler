# Research: sources/linux/arch/alpha/kernel/err_ev6.c

## Purpose
This file decodes EV6-family processor logout frames and implements the default EV6 machine-check path. It classifies I-box, M-box, and C-box error fields into Alpha machine-check dispositions and optionally emits detailed diagnostics.

## Important APIs/Data Structures
- `ev6_parse_ibox()`, `ev6_parse_mbox()`, `ev6_parse_cbox()`: per-block decoders for instruction cache, memory/cache, and cachebox status registers.
- `ev6_process_logout_frame()`: aggregates parser results for an `el_common_EV6_mcheck` frame and decides whether to dump the raw frame.
- `ev6_machine_check()`: top-level handler that syncs the CPU, pre-classifies the frame without printing, and escalates to reporting if needed.
- `ev6_register_error_handlers()`: currently a stub, but provides the EV6 registration hook expected by other platform files.
- Uses disposition constants such as `MCHK_DISPOSITION_REPORT`, `...DISMISS`, and `...UNKNOWN_ERROR`.

## Control Flow
`ev6_machine_check()` issues memory barriers and `draina()`, then calls `ev6_process_logout_frame(..., 0)` to classify the frame quietly. If the result is not dismissable, it switches the printk prefix to critical, prints a machine-check banner, calls `ev6_process_logout_frame(..., 1)` for detailed decode output, then releases the logout frame with `wrmces(0x7)`. Within frame processing, each parser looks for relevant error bits, returns `UNKNOWN_ERROR` if its block has no recognized error, and when printing emits decode text tied to syndrome, stream, source, and address fields. Unknown or partially decoded cases fall back to a raw logout-frame dump.

## Dependencies
- EV6 logout-frame structures from `<asm/err_ev6.h>` and common error types from `<asm/err_common.h>`.
- Generic dump helpers and macros from `"err_impl.h"` and `err_common.c`.
- Register access and CPU context helpers from `<asm/io.h>`, `<asm/irq_regs.h>`, `<asm/hwrpb.h>`, and `<asm/smp.h>`.

## Integration Points
- Serves as the fallback/default processor error handler for EV6-class systems.
- Is reused by `err_titan.c` for Privateer processor-frame handling.
- Calls `dik_show_regs(get_irq_regs(), NULL)` and generic dump helpers when reporting escalates.
- Exposes `ev6_machine_check()` and `ev6_process_logout_frame()` through `err_impl.h`.

## Risks
- Classification is bit-pattern driven; incomplete masks or misinterpreted field encodings can mislabel hardware errors or downgrade them to unknown.
- Dismiss logic is indirect: only frames that classify entirely as dismissable avoid reporting, so mixed/ambiguous cases still log loudly.
- The code assumes the system region layout matches `el_common_EV6_mcheck`; layout drift would break decoding.
- Verbose reporting changes the printk prefix mid-flow and relies on restoration on all paths.

## Test/Build Signals
- Build signals: depends on EV6-specific structures/macros and exports standard EV6 handler symbols.
- Runtime signals: critical machine-check banners, decoded cache/ECC messages, and optional raw logout-frame dumps.
- No dedicated tests exist; confidence comes from successful boot/runtime handling on EV6-derived Alpha platforms and sane decode output during injected or real machine checks.
