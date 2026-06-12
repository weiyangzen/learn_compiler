# Research: sources/linux/sound/pci/asihpi/hpi_internal.h

## Purpose

`hpi_internal.h` is the central private contract for the ASI HPI driver. It defines HPI bus/object/function identifiers, packed message and response layouts, PCI/resource descriptors, stream/control/cache payload structures, host-buffer status records, firmware/backend entry-point declarations, and OS/DMA helper prototypes used by the backend implementations.

## Important APIs and Data Structures

- OS abstraction prototypes include locked DMA memory allocation/free/validation/physical/virtual address access and microsecond delays.
- `hpi_handler_func` is the common signature for backend dispatchers such as `HPI_6000` and `HPI_6205`.
- Enumerations and macros define bus types, subsystem options, control attributes, buffer commands, PCI/vendor IDs, adapter-family helpers, message types, object types, and function IDs.
- `struct hpi_pci`, `struct hpi_adapter_specification`, and `struct hpi_resource` describe adapter discovery resources.
- `struct hpi_message`, `struct hpi_response`, their headers, payload unions, and `HPI_MESSAGE_SIZE_BY_OBJECT`/`HPI_RESPONSE_SIZE_BY_OBJECT` are the wire/control structures passed between host and backend/DSP.
- Stream data structures include `struct hpi_msg_format`, `struct hpi_msg_data`, compatibility data layouts, `struct hpi_buffer`, `struct hpi_hostbuffer_status`, and stream result payloads.
- Control-cache structures include `struct hpi_control_cache_info`, typed cache records for volume, meters, muxes, tuners, AES3, detectors, sample clock, microphone, PAD, and `struct hpi_control_cache_single`.
- `struct hpi_fifo_buffer` describes a power-of-two FIFO shared with DSP-side async-event handling.

## Control Flow

As a header, it does not execute. It shapes control flow by assigning object/function IDs that dispatchers switch on, by defining the message/response fields that backend code copies to DSP mailboxes, and by providing cache and host-buffer structures whose indices are advanced by host and DSP code. Packed layout is enabled around the core message and cache declarations to preserve ABI-compatible offsets.

## Dependencies

The header includes the public `hpi.h` API definitions and OS-specific `hpios.h`. It refers to Linux PCI devices, MMIO pointers, fixed-width integer types, public format/control constants, async event structures, and helper macros such as `compile_time_assert`. Backend C files and common helpers assume these declarations are already available.

## Integration Points

Every listed ASI HPI source file depends on this header directly or indirectly. `hpicmn.h` builds `struct hpi_adapter_obj` around `struct hpi_pci` and `struct hpi_hostbuffer_status`. `hpi6000.c` and `hpi6205.c` use the object/function IDs for dispatch, the message/response layout for DSP transport, stream buffer fields for data movement, and control-cache records for cache lookup. `hpidspcd.h` uses the compile-time assert helper and HPI error constants.

## Risks

The message, response, and cache structures are ABI-sensitive and in several places packed; changing sizes or field order can break userspace compatibility, DSP firmware communication, or 32-bit compatibility paths. Function-count macros and object IDs must stay synchronized with dispatch logic. Host-buffer index arithmetic assumes unsigned 32-bit counters and power-of-two buffer sizes in users of `struct hpi_hostbuffer_status`. The header contains broad contracts for features not implemented by every backend, so callers must still handle backend-specific invalid-function responses.

## Test and Build Signals

Build signals include clean compilation under 32-bit and 64-bit configurations, no compile-time assert failures for HPI message/response buffers, and no duplicate or mismatched function/object IDs. Runtime signals include correctly initialized responses for every object type, stable stream data structures across compatibility paths, valid host-buffer status pointers, and successful backend dispatch through `HPI_6000` or `HPI_6205`.
