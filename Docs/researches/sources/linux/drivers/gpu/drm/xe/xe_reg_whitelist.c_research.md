# Research: sources/linux/drivers/gpu/drm/xe/xe_reg_whitelist.c

## Purpose
Defines and processes per-engine register whitelist rules that allow or deny non-privileged userspace MMIO access to selected registers.

## Important APIs/Data Structures
- `register_whitelist[]` is an RTP table of platform/engine-specific whitelist actions.
- `xe_reg_whitelist_process_engine()` processes the table for one hardware engine.
- `whitelist_apply_to_hwe()` converts whitelist SR entries into `RING_FORCE_TO_NONPRIV` slot programming.
- `xe_reg_whitelist_print_entry()` and `xe_reg_whitelist_dump()` format entries.

## Control Flow
For each engine, RTP matches whitelist entries against platform, graphics/media version, engine class, and custom callbacks. Matching entries are stored in `hwe->reg_whitelist`; `whitelist_apply_to_hwe()` walks them, assigns sequential nonpriv slots, and adds actual slot writes to `hwe->reg_sr`. Dump helpers decode range/access/deny bits for diagnostics.

## Dependencies
Depends on engine/GT/OA register definitions, device/platform/step data, RTP, register save/restore, and GT debug printers.

## Integration Points
Runs during hardware engine setup and feeds engine register save/restore programming. OA and performance tooling rely on the whitelisted registers exposed here.

## Risks
Hardware has a fixed `RING_MAX_NONPRIV_SLOTS`; excess entries are logged and not programmed. Incorrect range/access flags can expose too much register access or block required userspace access. RTP platform predicates must remain aligned with hardware workarounds.

## Test/Build Signals
Build coverage verifies RTP macros and register names. Runtime diagnostics are whitelist dump output and successful userspace access to expected OA/timestamp/performance registers.
