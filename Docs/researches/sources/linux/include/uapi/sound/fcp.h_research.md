# Research: sources/linux/include/uapi/sound/fcp.h

## Purpose
This header defines the ALSA hwdep UAPI for the Focusrite Control Protocol driver. It allows privileged userspace to initialize the protocol, send proprietary FCP commands, and configure meter mapping and labels for supported Focusrite USB audio interfaces.

## Important APIs and Data Structures
Version macros include `FCP_HWDEP_MAJOR`, `FCP_HWDEP_MINOR`, `FCP_HWDEP_SUBMINOR`, `FCP_HWDEP_VERSION`, and extraction helpers. IOCTLs are `FCP_IOCTL_PVERSION`, `FCP_IOCTL_INIT`, `FCP_IOCTL_CMD`, `FCP_IOCTL_SET_METER_MAP`, and `FCP_IOCTL_SET_METER_LABELS`.

Structures are variable-length and packed: `fcp_init` stores two response sizes, two init opcodes, and concatenated responses; `fcp_cmd` stores opcode, request/response sizes, and in-place request/response data; `fcp_meter_map` stores map size, meter slots, and signed map entries; `fcp_meter_labels` stores a labels-size field followed by NUL-terminated labels.

## Control Flow
A client opens the hwdep node with sufficient privilege, queries protocol version, calls `FCP_IOCTL_INIT` to synchronize protocol sequence state, then sends `FCP_IOCTL_CMD` requests. Meter controls are configured by first setting the meter map, then setting labels for the established map. The documented flow requires initialization before commands or meter-map setup.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`. It is built on ALSA hwdep device infrastructure and expects CAP_SYS_RAWIO because it provides near-direct device control.

## Integration Points
The header integrates with the kernel Scarlett/Focusrite driver and userspace FCP daemons or control tools. It complements generic ALSA mixer controls by enabling vendor-specific configuration not represented by standard controls.

## Risks
The protocol is proprietary and privilege-sensitive. All flexible array sizes must be validated to avoid overruns. Command request and response data share the same buffer, so userspace must allocate for the larger of request and response. Meter map size/slot count cannot be changed after initial configuration according to the header contract.

## Test and Build Signals
Tests should compile userspace clients, query version, perform init, send a harmless command, configure a small meter map, and set matching labels. Negative tests should cover commands before init, undersized response buffers, malformed labels, and attempts to change fixed meter dimensions after setup.
