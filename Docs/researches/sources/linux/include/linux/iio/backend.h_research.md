# Research: sources/linux/include/linux/iio/backend.h

## Purpose
This header defines the IIO backend abstraction used by frontend converter drivers to control shared digital interfaces, buffering, test patterns, calibration, and debug functionality.

## Important APIs/Data Structures
Enums describe backend data type/source, test patterns, sample triggers, interface type, filter type, and capability bits. `struct iio_backend_data_fmt` describes per-channel data formatting. `struct iio_backend_ops` is the main callback table for enable/disable, channel control, data format/source, sample rate, test pattern, status, I/O delay, buffer request/free, ext info, interface queries, data size, oversampling, raw reads, debugfs access, filters, lane count, DDR, data streams, and transfer address. `struct iio_backend_info` registers a backend name, ops, and capabilities.

## Control Flow
Frontend drivers acquire a backend with managed lookup APIs, check capabilities, configure channel/interface parameters, request buffers, enable streams, and later disable or release through devm cleanup. Wrappers route calls through optional backend ops and expose ext-info callbacks to IIO channel attributes.

## Dependencies
It includes kernel types and `linux/iio/iio.h`; it forward-declares device, fwnode, channel, backend, and IIO device types.

## Integration Points
High-speed ADC/DAC frontends, FPGA or digital interface backends, IIO buffers, debugfs, firmware-node lookup, and channel extension code use this abstraction.

## Risks
Capability bits must reflect implemented operations. Backend/front-end ordering matters for enable, data stream, and buffer lifetime. Misconfigured data format or lane count can silently corrupt samples.

## Test/Build Signals
Build backend providers and frontend users. Runtime signals include backend lookup, capability checks, channel enable/disable, buffer request, sample-rate configuration, test patterns, debugfs register access, and stream enable/disable.
