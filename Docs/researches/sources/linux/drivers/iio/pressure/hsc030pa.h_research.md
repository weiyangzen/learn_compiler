# Research: sources/linux/drivers/iio/pressure/hsc030pa.h

## Purpose
This header defines the shared contract for Honeywell HSC/SSC common core and transport drivers. It describes packet size/timing, runtime state, chip metadata, receive callback type, transfer-function IDs, and the common probe prototype.

## Important APIs/Data Structures
- `HSC_REG_MEASUREMENT_RD_SIZE` is the 4-byte sensor frame size.
- `HSC_RESP_TIME_MS` defines the nominal conversion/response delay.
- `typedef hsc_recv_fn` abstracts bus-specific frame reads.
- `struct hsc_data` stores common runtime state, pressure calibration, scan buffer, and DMA-aligned raw buffer.
- `struct hsc_chip_data` carries validation and channel metadata.
- `enum hsc_func_id` enumerates transfer functions A, B, C, and F.
- `hsc_common_probe()` is the common entry point.

## Control Flow
The header itself has no control flow. It enforces the pattern where a bus driver implements `hsc_recv_fn`, then calls `hsc_common_probe()` so the core owns IIO registration and conversion logic.

## Dependencies
- Linux type definitions and IIO declarations.
- Shared by `hsc030pa.c` and transport wrappers in the same directory.

## Integration Points
- The scan-buffer layout must match the channel definitions in the common core.
- The receive callback is the only bus-specific hook in the common driver.
- Export/import namespace is `IIO_HONEYWELL_HSC030PA` in the implementation and transport modules.

## Risks
- Changing packet size, scan layout, or callback contract requires coordinated transport updates.
- `function` is a numeric firmware property; enum changes must preserve binding semantics.
- DMA alignment on `buffer` must be retained for bus controllers that require aligned transfers.

## Test/Build Signals
- Compile both common and transport modules to validate declarations and namespace usage.
- Runtime checks after header changes should include direct reads and buffered reads on every supported transport.
