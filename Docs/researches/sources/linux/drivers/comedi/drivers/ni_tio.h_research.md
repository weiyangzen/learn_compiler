# Research: sources/linux/drivers/comedi/drivers/ni_tio.h

## Purpose
`ni_tio.h` is the public interface contract for the NI general-purpose counter subsystem. It exposes the register enumeration, variant taxonomy, runtime data structures, and callable entry points that other Comedi NI drivers use to embed the generic counter implementation.

## Important APIs and Data Structures
- `enum ni_gpct_register` defines the logical register namespace used everywhere else in the subsystem. The values abstract hardware register slots into a stable software indexing scheme, including command, mode, load, input-select, DMA, status, gate2, and interrupt-enable registers.
- `enum ni_gpct_variant` captures the three supported hardware families: `e_series`, `m_series`, and `660x`. Many implementation branches in `ni_tio.c` and `ni_tiocmd.c` pivot on this value.
- `struct ni_gpct` is the per-counter runtime object. It ties a counter back to its parent `ni_gpct_device`, records its chip/counter index, caches user-supplied clock period metadata, and stores the optional `mite_channel`.
- `struct ni_gpct_device` is the top-level integration object. It holds the Comedi device pointer, hardware access callbacks, the variant selector, the counter array, the per-chip software register shadows, a lock protecting those shadows, and the route-table pointer.
- Function prototypes define the subsystem surface for construction, initialization, insn handlers, command handling, DMA/MITE linking, interrupt acknowledgment, and route inspection/mutation.

## Control Flow
- There is no executable control flow in this header; it is declarative.
- The expected lifecycle implied by the API is: parent driver constructs a `ni_gpct_device`, initializes counters, wires `struct ni_gpct` objects into subdevices, forwards insn/cmd operations into the exported helpers, and destroys the container at detach.

## Dependencies
- Includes `linux/comedi/comedidev.h`, so all users of this header compile in the Comedi device model.
- Forward references to `struct mite_channel` and `struct ni_route_tables` imply integration with the MITE DMA layer and NI route-translation support even though those definitions live elsewhere.

## Integration Points
- Parent drivers must supply register-level read/write callback functions to `ni_gpct_device_construct()`.
- Route-capable users can call `ni_tio_get_routing()`, `ni_tio_set_routing()`, and `ni_tio_unset_routing()` when exposing NI terminal routing to upper layers.
- DMA-aware users can attach a MITE channel through `ni_tio_set_mite_channel()` and rely on the command code in `ni_tiocmd.c`.

## Risks
- The header deliberately exposes internal-looking types like `struct ni_gpct_device`; that makes cross-module integration convenient but also couples callers to the exact ownership model and lifecycle expected by the subsystem.
- Because `enum ni_gpct_register` is used as an index into the software shadow array, any mismatch between enum ordering and implementation assumptions would be catastrophic at runtime.

## Test and Build Signals
- The include guard `_COMEDI_NI_TIO_H` and clean separation of public prototypes are the main build-health signals here.
- The breadth of exported function declarations shows this header is the stable compilation boundary for multiple NI drivers, so successful inclusion by those users is the primary validation path.
