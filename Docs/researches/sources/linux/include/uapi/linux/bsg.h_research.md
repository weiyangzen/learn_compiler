# Research: sources/linux/include/uapi/linux/bsg.h

## Purpose
This header defines the block SCSI generic v4 (`sg_io_v4`) ABI used for sending SCSI commands, task management functions, and transport requests through the bsg character interface.

## Important APIs/data structures
Protocol constants include `BSG_PROTOCOL_SCSI` and subprotocols for SCSI commands, task management, and transport operations. Queue placement flags are `BSG_FLAG_Q_AT_TAIL` and `BSG_FLAG_Q_AT_HEAD`. `struct sg_io_v4` is the main ABI object, carrying request CDB pointers, response/sense buffers, input and output data transfer pointers, request metadata, device and transport status, residual counts, timing, flags, and spare fields.

## Control flow
User space fills `sg_io_v4`, submits it through the bsg ioctl/read-write path, and the kernel updates status/result fields after command execution. The `guard` field identifies v4 requests, and transfer direction is represented by the din/dout lengths and pointers.

## Dependencies
The header includes `linux/types.h` and conditionally `linux/build_bug.h` for kernel-side layout checks. It relies on fixed-width UAPI types for 32/64-bit compatibility.

## Integration points
The file integrates with SCSI generic, block layer bsg devices, multipath/transport management utilities, and storage diagnostic tools. Its comments align some flag meanings with `sg.h` so tools can share queueing semantics.

## Risks
Pointer fields are encoded as `__u64`, so 32-bit user space and compat paths must handle address conversion carefully. Incorrect iovec counts, buffer lengths, or status interpretation can cause failed commands or data truncation. The structure is ABI-stable and spare fields should remain zero unless explicitly documented.

## Test/build signals
Useful build signals include compiling storage utilities against this header on 32-bit and 64-bit targets. Runtime tests include sending benign SCSI inquiry/test-unit-ready commands through bsg and checking device status, sense buffer population, residual accounting, and timeout behavior.
