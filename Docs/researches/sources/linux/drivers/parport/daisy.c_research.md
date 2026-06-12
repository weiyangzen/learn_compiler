# Research: sources/linux/drivers/parport/daisy.c

## Purpose

This file implements IEEE 1284.3 daisy-chain and multiplexor discovery for the parport subsystem. It discovers mux ports and daisy-chained devices, records a canonical device topology, opens devices by canonical number, and issues CPP command packets to select or deselect devices.

## Important APIs/Data Structures

- `struct daisydev` records a discovered logical device: linked-list node, backing `struct parport`, daisy-chain address, and canonical device number.
- `topology`, `topology_lock`, `numdevs`, and `daisy_init_done` hold global discovery state.
- Exported-style subsystem APIs include `parport_daisy_init()`, `parport_daisy_fini()`, `parport_open()`, `parport_close()`, `parport_daisy_select()`, and `parport_daisy_deselect_all()`.
- `daisy_driver` is a minimal `parport_driver` used so daisy devices can be registered through normal parport driver plumbing.
- Low-level helpers `cpp_daisy()` and `cpp_mux()` generate command packets on data/control lines.

## Control Flow

- `parport_daisy_init()` lazily registers `daisy_driver`, checks whether a physical port has a mux, clones additional mux ports with `clone_parport()`, and recursively analyzes each mux alias.
- For a selected mux port, it deselects all daisy devices, calls `assign_addrs()` to enumerate up to four daisy-chain devices, and then adds a legacy trailing device with daisy value `-1`.
- The legacy device ID is queried through `parport_device_id()`; if no devices are detected, the function resets the port once and retries.
- `assign_addrs()` sends the 1284.3 preamble, assigns sequential daisy addresses while status lines indicate additional devices, adds topology nodes, and asks each new device for its IEEE 1284 ID.
- `parport_open()` looks up a canonical device number under `topology_lock`, registers a parport device model, assigns its `daisy` field, and verifies that selectable daisy devices still map to the expected address.

## Dependencies

- Core parport APIs from `<linux/parport.h>`, including port registration, device registration, claiming, status/control/data access, and device ID retrieval.
- Kernel allocation, spinlock, scheduling, signal, and delay APIs.
- IEEE 1284 constants such as `IEEE1284_MODE_EPP`, `IEEE1284_MODE_ECP`, and compatibility/nibble/byte modes.

## Integration Points

- Built into the core parport object only when `CONFIG_PARPORT_1284=y`.
- Integrates with parport registration by cloning mux aliases via `parport_register_port()` and preserving `physport`/`muxport` relationships.
- `parport_open()` allows higher-level drivers to address devices by canonical IEEE 1284.3 number rather than raw port pointer.
- Selection commands are used before transfers so a daisy-chain device receives traffic in the mode requested by the caller.

## Risks

- Discovery state is global; gaps in `numdevs` are acknowledged as imperfect when topology entries are removed.
- `clone_parport()` reuses the real port's operations and base/IRQ/DMA, so alias correctness depends on `physport` and `muxport` being honored elsewhere.
- CPP command sequences are timing-sensitive and use fixed `udelay()` intervals.
- `add_dev()` silently drops a topology entry on allocation failure, which can leave discovery incomplete without a hard error.
- The retry reset path can disturb devices that were in an unusual but intentional state.

## Test/Build Signals

- Build signal: compiled only when `PARPORT_1284` adds `daisy.o` to `parport-objs`.
- Runtime signal: mux detection logs additional ports and daisy discovery logs the number of found chained devices under debug output.
- Behavioral signal: `parport_open()` should succeed for detected canonical IDs and fail when the selected daisy address no longer matches.
- Hardware signal: IEEE 1284.3 muxes should produce two or four logical ports; other mux counts are intentionally ignored.
