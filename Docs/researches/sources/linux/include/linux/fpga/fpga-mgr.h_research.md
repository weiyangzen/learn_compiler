# Research: sources/linux/include/linux/fpga/fpga-mgr.h

## Purpose
This header defines the generic FPGA manager framework. Managers abstract FPGA configuration engines and provide a common path for loading firmware buffers or scatter-gather images into programmable logic.

## Important APIs/Data Structures
- `enum fpga_mgr_states` tracks power, reset, firmware request, parse, write, completion, error, and operating states.
- Image flags include partial reconfiguration, external config, encrypted bitstream, LSB-first bitstream, and compressed bitstream.
- `struct fpga_image_info` describes firmware name, buffer or scatterlist data, timeouts, header/data sizes, region id, owning device, and optional DT overlay.
- `struct fpga_compat_id` stores a 128-bit compatibility id.
- `struct fpga_manager_info` packages manager registration parameters.
- `struct fpga_manager_ops` defines low-level state/status, parse, write-init, buffer write, SG write, write-complete, remove, and attribute hooks.
- `struct fpga_manager` stores the registered device, lock, state, compat id, ops, owner, and private data.
- Public APIs allocate/free image info, load images, lock/unlock managers, get/put managers, and register/unregister managed or unmanaged managers.

## Control Flow
Providers register an FPGA manager with ops. Consumers allocate and populate `fpga_image_info`, get and lock the manager, then call `fpga_mgr_load()`. The core parses headers, initializes hardware, writes data through either buffer or SG callbacks, completes programming, updates state, and releases resources.

## Dependencies
The header depends on mutexes, platform devices, module ownership, and scatter-gather declarations.

## Integration Points
FPGA bridge and region frameworks build on manager loading. Low-level SoC or bus drivers implement `fpga_manager_ops`; firmware/overlay consumers supply `fpga_image_info`.

## Risks
Header parsing may require more bytes and return `-EAGAIN`. `skip_header`, `header_size`, and `data_size` must align with bitstream format. Partial/encrypted/compressed flags require hardware support. Manager locking must prevent concurrent programming.

## Test/Build Signals
Build providers with both registration APIs. Runtime tests should cover state transitions, parse/write error states, SG vs contiguous writes, partial reconfiguration flags, timeout fields, compat-id checks, and devm cleanup.
