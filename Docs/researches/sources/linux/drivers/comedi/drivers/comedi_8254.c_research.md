# Research: sources/linux/drivers/comedi/drivers/comedi_8254.c

## Purpose
`comedi_8254.c` is a generic support module for 8254 programmable interval timers. End users do not attach it directly; other Comedi drivers allocate a `struct comedi_8254`, use the exported timer helpers, and optionally expose the counters as a Comedi counter subdevice.

## Important APIs/data structures
- `struct comedi_8254`: central state object containing I/O callback, address context, oscillator base, divisor state, per-counter busy flags, and optional driver-specific `insn_config`.
- Exported low-level operations: `comedi_8254_status()`, `comedi_8254_read()`, `comedi_8254_write()`, `comedi_8254_set_mode()`, `comedi_8254_load()`.
- Timing helpers: `comedi_8254_ns_to_timer()`, `comedi_8254_cascade_ns_to_timer()`, `comedi_8254_update_divisors()`, `comedi_8254_pacer_enable()`.
- Exposure helpers: `comedi_8254_subdevice_init()` and `comedi_8254_set_busy()`.
- Constructors: `comedi_8254_io_alloc()` and `comedi_8254_mm_alloc()`.

## Control flow
- Allocation flows through `comedi_8254_io_alloc()` or `comedi_8254_mm_alloc()`, which choose an 8/16/32-bit I/O callback and delegate to `__i8254_init()`.
- `__i8254_init()` validates the access width, allocates and zeroes the timer object, stores the access callback/context, sets a default oscillator base if needed, and resets all three counters to mode 0 binary.
- Counter operations call into internal byte-oriented read/write wrappers, which abstract over PIO vs MMIO width.
- `comedi_8254_subdevice_init()` builds a standard Comedi counter subdevice whose insn handlers delegate to `comedi_8254_insn_read()`, `comedi_8254_insn_write()`, and `comedi_8254_insn_config()`.
- The insn-config path handles reset, mode-setting, and read-status directly, then falls back to a driver-supplied `i8254->insn_config` callback for board-specific extensions.

## Dependencies
- Core Comedi device/subdevice abstractions from `comedidev.h`.
- Timer constants and API declarations from `linux/comedi/comedi_8254.h`.
- Linux I/O helpers for both port I/O and MMIO access.
- No direct PCI/ISA dependency; bus specifics are pushed into callback/context selection.

## Integration points
- Other drivers commonly store the allocated `struct comedi_8254 *` in `dev->pacer` and call its timing helpers while reserving specific counters with `comedi_8254_set_busy()`.
- The module’s exported symbols make it a shared utility layer across multiple driver families in the Comedi tree.
- Driver-specific extensions plug into the generic counter subdevice through the `insn_config` callback pointer.

## Risks
- Busy-flag enforcement is the main protection against accidental reuse of counters already dedicated to pacer generation. Drivers must mark those counters correctly.
- Timing conversion helpers depend on correct `osc_base` values from callers; a wrong oscillator value silently produces wrong pacing.
- The cascade timing search in `comedi_8254_cascade_ns_to_timer()` is more complex than the single-counter path and is a potential area for edge-case regressions.

## Test/build signals
- Source metadata marks the module status as `works`.
- Exported API surface is explicit via `EXPORT_SYMBOL_GPL`, making linkage failures visible at build/integration time.
- There are no self-tests in the file; validation comes from the many board drivers that reuse these helpers for pacer generation and exposed counter subdevices.
