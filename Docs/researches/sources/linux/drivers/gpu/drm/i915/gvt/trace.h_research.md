# Research: sources/linux/drivers/gpu/drm/i915/gvt/trace.h

## Purpose
`trace.h` defines Linux tracepoint events for Intel GVT-g. The events cover shadow page table lifecycle, guest graphics-memory translation, out-of-sync page tracking, command scanning, interrupt/MSI injection, and render MMIO context switching.

## Important APIs/Data Structures
- Trace events include `spt_alloc`, `spt_free`, `gma_index`, `gma_translate`, `spt_refcount`, `spt_change`, `spt_guest_change`, `oos_change`, `oos_sync`, `gvt_command`, `write_ir`, `propagate_event`, `inject_msi`, and `render_mmio`.
- `TRACE_SYSTEM` is set to `gvt`, so generated tracepoints are grouped under the GVT trace subsystem.
- Fixed string buffer lengths include `MAX_BUF_LEN`, `GVT_CMD_STR_LEN`, and `GVT_TEMP_STR_LEN`.
- `gvt_command` uses a dynamic array for raw command dwords, allowing variable command-length tracing.

## Control Flow
The header is consumed by the kernel tracepoint generator. Normal code calls generated `trace_*` functions, and this file supplies the field layout, assignment logic, and print format for each event. The final `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `#include <trace/define_trace.h>` block enables tracepoint generation when included from `trace_points.c`.

## Dependencies
- Uses Linux tracepoint macros from `<linux/tracepoint.h>`.
- Uses `<linux/stringify.h>`, `<linux/types.h>`, and `<asm/tsc.h>`.
- Generated trace definitions depend on being included with `CREATE_TRACE_POINTS` exactly once from `trace_points.c`.

## Integration Points
- Shadow page table and GTT code can emit SPT and GMA translation events.
- Command parser/scanner code can emit `gvt_command` for inspected command buffers.
- Interrupt emulation code can emit `write_ir`, `propagate_event`, and `inject_msi`.
- MMIO context switch code can emit `render_mmio`, tying into scheduler ownership changes.

## Risks
- Tracepoint argument types must match all call sites; changing `char *` vs `const char *`, integer width, or dynamic array length can break builds.
- Buffer lengths are small for register/action names, so long strings will be truncated by `snprintf`.
- `gvt_command` copies `cmd_len * sizeof(*cmd_va)` from a caller-provided pointer, so call sites must pass valid memory for the full traced command.
- Trace include path is relative to the kernel tracing build system and is sensitive to file moves.

## Test/Build Signals
- Build signal is successful compilation of `trace_points.c` with generated trace definitions.
- Runtime signal is presence of GVT events under tracing infrastructure, typically `/sys/kernel/tracing/events/gvt/`.
- Enabling events while running guest workloads should produce command, translation, interrupt, and MMIO-switch traces without warnings or malformed output.
