# Research: sources/linux/sound/pci/asihpi/hpimsgx.c

## Purpose

`hpimsgx.c` implements the extended HPI message router with response caching and per-owner stream open tracking. It maps PCI devices to hardware HPI entry points, routes subsystem/adapter/mixer/stream messages, caches open responses, and cleans up user-owned streams when a file or subsystem closes.

## Important APIs and Data Structures

The public entry point is `hpi_send_recv_ex()`. Static state includes `hpi_entry_points[]`, `msgx_lock`, cached response arrays for adapter, mixer, outstream, and instream opens, `aDAPTER_INFO[]`, and owner-tracking `asi_open_state` matrices. `asihpi_pci_tbl[]` is populated from `hpipcida.h`. Internal helpers include `hpi_lookup_entry_point_function()`, `hw_entry_point()`, message dispatchers, stream open/close functions, `adapter_prepare()`, `HPIMSGX__init()`, `HPIMSGX__reset()`, and `HPIMSGX__cleanup()`.

## Control Flow

`hpi_send_recv_ex()` validates request type and adapter index, logs the request, then dispatches by `phm->object`. Subsystem driver-load resets cache state; create-adapter looks up a PCI entry point, calls it, records the returned adapter index, then pre-opens adapter, streams, and mixer through `adapter_prepare()`. Stream opens check bounds and ownership under `msgx_lock`, reset the hardware stream, then return the cached open response. Close and cleanup paths reset streams, free host buffers, reset groups, and clear ownership.

## Dependencies

The file depends on HPI internals, version constants, message initialization, common subsystem handling via `HPI_COMMON`, debug helpers, OS spinlock wrappers from `hpios.h`, and hardware handlers referenced as `HPI_6000` and `HPI_6205` through PCI table driver data.

## Integration Points

`hpioctl.c` calls this function for user-space ioctl and kernel-owner traffic. Hardware HPI modules receive messages through `hw_entry_point()`. `hpifunc.c` reaches this layer through exported `hpi_send_recv()`.

## Risks

The cached open model is sensitive to stale adapter info after failed creation or delete. Owner matching relies on file pointers or `HOWNER_KERNEL`, so incorrect owner propagation can leak open state or reject valid closes. Bounds checks are present for streams, but many paths assume prepared adapter metadata is valid. Disabling logging after DSP communication errors may hide subsequent diagnostic detail.

## Test and Build Signals

Build signals include valid references to HPI handler symbols and PCI table data. Runtime signals include successful driver-load/create-adapter sequencing, cached open responses matching hardware capabilities, `HPI_ERROR_OBJ_ALREADY_OPEN` for duplicate user opens, cleanup on `release()`, and correct fallback errors for invalid adapter, object, or function messages.
