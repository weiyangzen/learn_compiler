# Research: sources/linux/include/uapi/fwctl/fwctl.h

## Purpose
`fwctl.h` defines the generic userspace ABI for firmware-control devices. It provides a stable ioctl envelope for discovering device-specific firmware-control formats and delivering scoped RPC requests to firmware.

## Important APIs/Data Structures
The ioctl type is `FWCTL_TYPE` (`0x9A`) with `FWCTL_INFO` and `FWCTL_RPC`. `enum fwctl_device_type` identifies MLX5, CXL, BNXT, and PDS payload formats. `struct fwctl_info` uses an explicit `size`, `flags`, output device type, device-data length, and pointer. `enum fwctl_rpc_scope` defines configuration and debug access scopes. `struct fwctl_rpc` carries size, scope, input/output buffer lengths, and aligned userspace pointers.

## Control Flow
Userspace opens an fwctl device, calls `FWCTL_INFO` to discover the device type and optional device-specific data, then formats `FWCTL_RPC` buffers according to that device type. The kernel validates the size-prefix convention, rejects non-zero unknown tail bytes, enforces scope permissions, sends the RPC to firmware, and returns device-specific status in the output buffer.

## Dependencies
The header depends on `linux/types.h` and `linux/ioctl.h`. Device-specific headers under `uapi/fwctl/` depend on this generic carrier model.

## Integration Points
It is the common ABI boundary for fwctl-capable device drivers and vendor firmware tools. Security integration is through capability checks, lockdown compatibility, and kernel taint behavior for invasive debug scopes.

## Risks
RPC interfaces are powerful and device-specific, so scope enforcement and strict structure-size validation are critical. Callers must separate ioctl delivery errors from firmware-returned errors encoded in output buffers.

## Test/Build Signals
Tests should cover size-prefix compatibility, zero-tail validation, device-type discovery, each scope's permission behavior, hot-unplug `ENODEV`, malformed pointers/lengths, and vendor-specific RPC round trips.
