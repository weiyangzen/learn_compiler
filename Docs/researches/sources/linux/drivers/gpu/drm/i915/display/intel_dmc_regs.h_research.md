# Research: sources/linux/drivers/gpu/drm/i915/display/intel_dmc_regs.h

## Purpose
This header defines Display Microcontroller register offsets, event IDs, interrupt bits, flip-queue RAM formats, wake-lock registers, residency counters, and adaptive DCB registers for i915 display DMC support. It is the register contract consumed by DMC firmware loading, pipe DMC control, flip queue, wake-lock, and debug code.

## Important APIs/Data Structures
- `enum dmc_event_id`, `enum maindmc_event_id`, and `enum pipedmc_event_id` enumerate firmware event IDs used in DMC event handler control registers. Main DMC events include compare/timer/count events, per-pipe scanline/vblank/hblank/vsync/plane flip events, errors, power-state signals, audio events, and firmware fault IDs. Pipe DMC events cover pipe-local timers, scanline/vblank/flip events, adaptive DCB triggers, GTT errors, PSR/DSI idle, latency, and fault IDs.
- DMC program and event handler macros include `DMC_PROGRAM()`, `DMC_EVT_HTP()`, `DMC_EVT_CTL()`, `DMC_EVT_CTL_ENABLE`, type masks, and event ID masks.
- Pipe DMC control/status macros include `PIPEDMC_CONTROL()`, `MTL_PIPEDMC_CONTROL`, `PIPEDMC_CTL()`, `PIPEDMC_STATUS()`, `PIPEDMC_FQ_CTRL()`, `PIPEDMC_FQ_STATUS()`, scanline compare registers, interrupt registers, and PKGC block registers.
- Flip queue macros include `PIPEDMC_FPQ_*`, `PIPEDMC_FQ_RAM()`, Lunar Lake `LNL_FQ_*` fields, Panther Lake `PTL_FQ_*` fields, and undocumented DMC variables for execution timing.
- Wake-lock and power debug macros include DMC residency counter registers, `DMC_WAKELOCK_CFG`, `DMC_WAKELOCK1_CTL`, request/ack bits, and W2 PTS pipe selection fields.
- Adaptive DCB macros include `PIPEDMC_DCB_CTL`, VMIN/VMAX, max increase/decrease, guardband, slope, vblank, debug, event-control, flip-count, and balance-reset registers.

## Control Flow
This header has no runtime control flow, but its macros encode address selection flow. `_DMC_REG_MMIO_BASE()` chooses main DMC versus pipe DMC base; pipe DMC base changes with display version. `_MMIO_PIPE()` and `_MMIO_PIPEDMC_FPQ()` choose pipe-specific and queue-specific register offsets. Code using event handlers writes `DMC_EVT_CTL()` and `DMC_EVT_HTP()` pairs, while pipe control code toggles `PIPEDMC_ENABLE` or `PIPEDMC_ENABLE_MTL(pipe)` depending on platform.

## Dependencies
- Includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, `_PICK_EVEN`, `_PICK_EVEN_2RANGES`, `_PIPE`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.
- Depends on display version/platform conventions and DMC id values supplied by implementation code for base address selection.
- Some macros use display pipe identifiers and flip queue identifiers expected from surrounding i915 display headers.

## Integration Points
- `intel_dmc.c` uses this header to load DMC payloads, validate firmware MMIO ranges, configure event handlers, enable/disable pipe DMCs, handle interrupts, read debug counters, and program adaptive DCB.
- `intel_dmc_wl.c` uses `DMC_WAKELOCK_CFG`, `DMC_WAKELOCK1_CTL`, and wake-lock request/ack bits.
- Flip queue code uses pipe DMC queue registers and queue entry field definitions to submit DSB work to firmware.
- Power management and debugfs code use the residency/debug counter registers to observe DC state transitions.

## Risks
- Register offsets are hardware contracts; a wrong base or display-version branch can direct writes to unrelated display registers.
- Event ID values are firmware ABI values. Reordering or renumbering an enum would break firmware handler matching even if C compilation succeeds.
- Some macros assume parameters exist in the caller scope. For example `PIPEDMC_FPQ_LINES_TO_W1` and `PIPEDMC_FPQ_LINES_TO_W2` expand with `pipe` but do not declare it as a macro parameter, so misuse is easy.
- Version-specific queue entry layouts differ between LNL and PTL. Mixing `LNL_FQ_*` and `PTL_FQ_*` fields would produce malformed firmware queue entries.
- Interrupt mask choices and error bits affect whether firmware faults are visible or noisy.

## Test/Build Signals
- Build coverage comes from all C files that expand these register macros; undefined parameter-style macro mistakes show up only when a macro is used.
- Runtime signals include successful DMC firmware load assertions, pipe DMC enable bits, flip queue completion interrupts, ATS/GTT fault logs, DCB behavior, and residency/debug counter movement.
- Hardware validation should cover multiple display versions because base-address macros differ for Gen12, Gen13/14, display version 20, and display version 30+ paths.
