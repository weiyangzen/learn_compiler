# Research: sources/linux/drivers/soc/fsl/qe/tsa.h

## Purpose
This private header defines the TSA serial handle contract consumed by CPM/QE drivers in this directory. It hides the implementation of `struct tsa_serial` while exposing lookup, lifetime, connect/disconnect, and information queries.

## Important APIs and Data Structures
The header declares phandle lookup with `tsa_serial_get_byphandle`, devres lookup with `devm_tsa_serial_get_byphandle`, and lifetime release with `tsa_serial_put`. Runtime control is `tsa_serial_connect` and `tsa_serial_disconnect`. `struct tsa_serial_info` carries RX/TX frame sync rate, bit rate, and number of time slots. `tsa_serial_get_info` copies that data, and `tsa_serial_get_num` returns a QE UCC number where supported.

## Control Flow
Consumers include this header, request a serial from an OF node, connect it before programming the serial controller, query info for QMC/TDM setup, and release the reference manually or through devres. The header itself has no executable flow.

## Dependencies
It depends only on Linux types and forward declarations for `device_node`, `device`, and the opaque serial handle. Implementations live in `tsa.c`; callers need the corresponding TSA driver to have probed.

## Integration Points
`qmc.c` uses the devres getter, serial info, serial number, and connect/disconnect APIs. Other QE/CPM serial drivers can use the same contract without knowing the TSA's internal register layout.

## Risks
Because `struct tsa_serial` is opaque, all lifetime and validity guarantees come from the implementation. Callers must honor error pointers from getters and must not cache serial info as static hardware truth if the route configuration can vary by platform.

## Test and Build Signals
Header build coverage is provided by compiling TSA consumers. Link-time exported symbol resolution confirms that `tsa.c` is present when consumers use these declarations.
