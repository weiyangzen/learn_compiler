# Research: sources/linux/drivers/dpll/dpll_core.h

## Purpose
- Declares the internal data structures and helper prototypes shared across the DPLL core implementation and adjacent subsystem files.
- Defines the private representation of DPLL devices, pins, and pin-reference links that back the exported subsystem APIs.

## Important APIs/Data Structures
- `struct dpll_device` stores the subsystem-assigned ID, driver-supplied `device_idx`, `clock_id`, owning module, DPLL type, registered pin references, refcount, optional ref-tracker directory, and registration list.
- `struct dpll_pin` stores the subsystem-assigned pin ID, driver pin index, creator identity, optional firmware-node handle, xarrays for DPLL refs, parent-pin refs, ref-sync pairs, copied pin properties, refcount, and RCU node for deferred destruction.
- `struct dpll_pin_ref` is the shared link structure that can point either to a `dpll_device` or another `dpll_pin`, along with its registration list and refcount.
- Declared helpers include private-data accessors (`dpll_priv()`, `dpll_pin_on_dpll_priv()`, `dpll_pin_on_pin_priv()`), ops lookup (`dpll_device_ops()`, `dpll_pin_ops()`), global lookup (`dpll_device_get_by_id()`), and xarray first-entry access (`dpll_xa_ref_dpll_first()`).
- The header also exports the global xarrays `dpll_device_xa`, `dpll_pin_xa`, the subsystem mutex `dpll_lock`, and notification helpers `dpll_device_notify()` and `dpll_pin_notify()`.

## Control Flow
- This header has no runtime logic by itself, but it defines the object layout that `dpll_core.c` allocates, mutates, and frees under the subsystem mutex.
- The declarations encode the expected control flow boundaries: allocation/registration happens in the core, while other subsystem files can inspect objects through the helper functions and globals declared here.

## Dependencies
- Depends on the public kernel DPLL UAPI-facing definitions in `<linux/dpll.h>`.
- Pulls in list handling, refcounting, ref-tracker support, and the internal `dpll_nl.h` declarations used by nearby implementation files.

## Integration Points
- Shared by `dpll_core.c` and the DPLL netlink implementation files, so it is the private ABI for the subsystem internals.
- Exposes just enough of the internal object graph for non-core DPLL files to traverse registrations, query owner ops, and send notifications.

## Risks
- Changes to these struct layouts are high impact because they affect all in-tree DPLL core users, not just one translation unit.
- The header exposes internal globals and object definitions rather than opaque handles, so accidental misuse by adjacent files can bypass invariants enforced in `dpll_core.c`.
- Because `struct dpll_pin` destruction is RCU-based, consumers of fields declared here must respect the lifetime rules established by the core implementation.

## Test/Build Signals
- Primary signal is successful compilation of the DPLL core and netlink sources against these declarations.
- Runtime issues would show up indirectly as broken registration traversal, invalid private-data lookups, or lifetime bugs in code that uses these internals.
