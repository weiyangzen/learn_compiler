# Research: sources/linux/include/linux/soc/qcom/apr.h

## Purpose
Defines Qualcomm APR/GPR packet-router bus interfaces used by audio and remote-service drivers to send packets to DSP services and receive callbacks.

## Important APIs/Data Structures
The header declares `aprbus`, APR/GPR header-field macros, packet/version constants, basic response opcodes, packed APR/GPR header and packet structs, router service ports, APR devices, and APR drivers. APIs register/unregister APR drivers, send APR/GPR packets, and allocate/free/send through GPR ports.

## Control Flow
Drivers register an APR/GPR driver, bind to a service device, allocate optional GPR ports, construct packets with correct headers and payload size, send through the router, and receive responses through callbacks.

## Dependencies
Depends on spinlocks, device/driver core, module driver helpers, APR/GPR binding constants, lists, and packed wire-format layout.

## Integration Points
Qualcomm audio DSP, service-router, and remoteproc clients use this bus to communicate with APR/GPR services. `module_apr_driver()` and `module_gpr_driver()` tie service drivers into module init/exit.

## Risks
Headers are firmware ABI: size, endianness, and bitfield packing must match firmware. Packet size/header-size macros must be correct. Callback lifetime must match device and port lifetime.

## Test/Build Signals
Build signals include APR/GPR service drivers compiling. Runtime signals include service probe, packet sends, accepted/basic responses, callback invocation, and clean teardown.
