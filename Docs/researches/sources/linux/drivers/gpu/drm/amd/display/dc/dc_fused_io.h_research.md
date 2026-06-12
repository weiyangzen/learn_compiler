# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dc_fused_io.h

## Purpose
This header declares DC fused I/O helpers that perform atomic write-poll-read sequences over I2C or AUX using a `dc_link`.

## Important APIs/Data Structures
- `dm_atomic_write_poll_read_i2c` accepts write, poll, and mutable read `mod_hdcp_atomic_op_i2c` descriptors plus poll timeout and mask.
- `dm_atomic_write_poll_read_aux` provides the same contract for `mod_hdcp_atomic_op_aux`.
- Both functions return `bool` and rely on caller-provided operation buffers for data exchange.

## Control Flow
There is no executable flow in the header. It defines the interface implemented by `dc_fused_io.c`, where operations are converted into DMUB fused commands and executed as one sequence.

## Dependencies
The header includes `mod_hdcp.h` for atomic operation descriptors and forward-declares `struct dc_link`. Implementation users also depend on DMUB command support through the C file.

## Integration Points
The API is intended for HDCP and display-link authentication flows that require tightly ordered bus operations. It abstracts whether the operation uses direct I2C or AUX-backed access.

## Risks
The API exposes raw pointers for operation descriptors and mutable read buffers. Callers must guarantee valid link/DDC state, buffer lifetimes, and operation sizes that fit the DMUB fused request buffer.

## Test/Build Signals
Build signals are prototype matches with HDCP callers. Runtime signals include successful HDCP write-poll-read transactions over native DDC and AUX paths.
