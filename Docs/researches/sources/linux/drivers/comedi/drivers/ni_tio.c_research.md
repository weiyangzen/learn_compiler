# Research: sources/linux/drivers/comedi/drivers/ni_tio.c

## Purpose
`ni_tio.c` is the core implementation for National Instruments general-purpose counter/timer support used by other Comedi NI drivers rather than by end users directly. It owns register programming, software shadow copies, source/gate routing translation, counter arm/disarm behavior, synchronous initialization, and the instruction-level read/write/config paths for a `struct ni_gpct`.

## Important APIs and Data Structures
- `struct ni_gpct` and `struct ni_gpct_device` are the central runtime objects. The device object carries hardware callbacks, variant type, routing tables, and per-chip software register images; each counter object stores index metadata, an optional `mite_channel`, and a lock.
- Exported APIs define the module surface for other drivers: `ni_tio_write()`, `ni_tio_read()`, `ni_tio_set_bits()`, `ni_tio_get_soft_copy()`, `ni_tio_arm()`, `ni_tio_set_gate_src()`, `ni_tio_set_gate_src_raw()`, `ni_tio_insn_config()`, `ni_tio_insn_read()`, `ni_tio_insn_write()`, `ni_tio_get_routing()`, `ni_tio_set_routing()`, `ni_tio_unset_routing()`, `ni_tio_init_counter()`, `ni_gpct_device_construct()`, and `ni_gpct_device_destroy()`.
- Variant-specific helpers such as `ni_m_clk_src()`, `ni_660x_clk_src()`, `ni_m_set_gate()`, and `ni_660x_set_gate2()` convert generic Comedi counter route encodings into hardware register fields.

## Control Flow
- Attachment in a parent driver starts with `ni_gpct_device_construct()`, which allocates the counter container, sets callback pointers, sizes the per-chip shadow-register array, and initializes per-counter locks.
- `ni_tio_init_counter()` resets hardware state, clears load registers, disables DMA and interrupts, and seeds the software register copies into a known baseline.
- Configuration flows through `ni_tio_insn_config()`, which dispatches to counter-mode setup, arm/disarm, clock-source programming, gate-source programming, other-source programming for encoder A/B/Z, or status queries.
- Data access uses `ni_tio_insn_read()` and `ni_tio_insn_write()`. Reads can return the current latched count or the shadowed load registers. Writes either stage load registers directly or push a transient `GI_LOAD` pulse into the command register.
- Route inspection and mutation for externally visible terminals go through `ni_tio_get_routing()`, `ni_tio_set_routing()`, and `ni_tio_unset_routing()`, which reinterpret destination names and call lower-level gate/A/B/Z helpers.

## Dependencies
- Includes `ni_tio_internal.h`, which contributes the register macros, bit definitions, and helper prototypes used throughout the file.
- Relies on Comedi core types such as `struct comedi_device`, `struct comedi_subdevice`, `struct comedi_insn`, command constants like `INSN_CONFIG_*`, and generic route name helpers such as `NI_CtrGate()` and `NI_COUNTER_NAMES_BASE`.
- Uses Linux allocation and synchronization primitives from `linux/slab.h` and spinlocks for software register shadow consistency.

## Integration Points
- Parent NI drivers must provide the actual register read/write callbacks when constructing `struct ni_gpct_device`.
- The optional routing integration comes from `counter_dev->routing_tables`; route validation and translation logic assumes higher-level drivers provide the correct tables for their hardware family.
- Command/DMA handling is not implemented here; it is delegated to `ni_tiocmd.c`, which operates on the same `struct ni_gpct` objects and shared register definitions.

## Risks
- M-series second-gate handling is explicitly incomplete: `ni_m_set_gate2()` and `ni_m_gate2_to_generic_gate()` pass through undocumented raw bits, so behavior depends on unknown hardware semantics.
- `ni_tio_insn_write()` notes that writing the live load register while armed is unsafe and does not guard against that state.
- Correctness depends on maintaining the software shadow register array in sync with hardware writes; direct out-of-band hardware modification by another component would break getters and route reporting.
- Clock and route decoding are variant-specific. Invalid or partially documented route encodings return `-EINVAL`, which is safe, but missing route-table coverage in parent drivers will surface as configuration failures.

## Test and Build Signals
- The file exports a broad symbol surface with `EXPORT_SYMBOL_GPL()`, which is a strong signal that it is meant to be linked by multiple NI driver modules.
- `MODULE_DESCRIPTION("Comedi support for NI general-purpose counters")` and the constructor/destructor split indicate this file is built as a reusable subsystem rather than a board-specific endpoint.
- There are no self-tests in the file. Practical verification signals are limited to successful module build, route/config instruction success, and correct parent-driver integration.
