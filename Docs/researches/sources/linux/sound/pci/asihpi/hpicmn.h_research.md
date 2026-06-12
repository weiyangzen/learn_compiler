# Research: sources/linux/sound/pci/asihpi/hpicmn.h

## Purpose

`hpicmn.h` declares the common adapter object, IRQ result constants, control-cache wrapper, adapter registry functions, cache helper APIs, response validation, and the common subsystem handler used by ASI HPI backends.

## Important APIs and Data Structures

- `adapter_int_func` is the callback type used for adapter IRQ query/clear operations.
- `HPI_IRQ_NONE`, `HPI_IRQ_MESSAGE`, and `HPI_IRQ_MIXER` define backend interrupt classifications.
- `struct hpi_adapter_obj` is the shared adapter record: PCI resources, type/index, DSP lock, crash/cache flags, backend-private pointer, IRQ callback, and stream host-buffer status pointers.
- `struct hpi_control_cache` wraps a DSP control-cache memory area with initialization state, adapter index, control count, byte size, lookup-pointer array, and raw cache pointer.
- Registry functions are `hpi_find_adapter()`, `hpi_add_adapter()`, and `hpi_delete_adapter()`.
- Cache functions include lookup/synthesis, allocation/free, and set-state synchronization variants for full cache wrappers and single cache records.
- `hpi_validate_response()` and `HPI_COMMON()` are declared for shared response checking and subsystem handling.

## Control Flow

The header itself has no executable flow. It enables backend control flow by defining the adapter object that dispatchers retrieve, lock, and pass to hardware-specific paths. The cache APIs allow a backend to try a cache hit before forwarding a control request to DSP hardware, then synchronize cached state after a successful set operation.

## Dependencies

It depends on declarations from `hpi_internal.h`, including `struct hpi_pci`, `struct hpi_hostbuffer_status`, `struct hpi_message`, `struct hpi_response`, cache record structures, and `hpi_handler_func`. It also relies on OS spinlock definitions made available through the internal header.

## Integration Points

`hpi6000.c` and `hpi6205.c` include this header to register adapters, find adapters on message entry, lock DSP access, expose host-buffer status arrays, call cache helpers, and validate DSP responses. `hpicmn.c` implements the declarations and owns the global adapter list behind them.

## Risks

`struct hpi_adapter_obj` is copied into the common adapter registry, so any pointer in it must remain valid after the copy and backend code must avoid using stale stack-local adapter objects. `priv` ownership is backend-specific and must be freed by that backend before deleting the common registry entry. Host-buffer status pointers are optional and valid only for backends that set them. IRQ callback meaning is backend-specific even though the result constants are shared.

## Test and Build Signals

Build signals include clean compilation of both backends and `hpicmn.c` against this shared structure. Runtime signals include successful adapter lookup by index, valid DSP locking through `dsp_lock`, stable host-buffer info pointers on 6205 adapters, cache helper success on cached controls, and correct IRQ classifications from backends that implement `irq_query_and_clear`.
