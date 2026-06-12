# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper.c

## Purpose
Acts as the top-level packet-I/O orchestration layer for Octeon executive networking. It identifies interface modes, discovers port counts, programs IPD/PIP/PKO policy, applies errata, enables hardware data paths, and exposes unified link get/set APIs.

## Important APIs/Data Structures
- `static int interface_port_count[9]`: shared discovered port counts per interface.
- Interface-mode decoders: `__cvmx_get_mode_cn68xx()`, `__cvmx_get_mode_octeon2()`, `__cvmx_get_mode_cn7xxx()`, and public `cvmx_helper_interface_get_mode()`.
- Discovery/setup APIs: `cvmx_helper_get_number_of_interfaces()`, `cvmx_helper_interface_enumerate()`, `cvmx_helper_interface_probe()`, `cvmx_helper_initialize_packet_io_global()`, and `cvmx_helper_ipd_and_packet_input_enable()`.
- Link APIs: `cvmx_helper_link_get()` and `cvmx_helper_link_set()`.

## Control Flow
Initialization begins with optional errata handling and L2 arbitration tweaks in `cvmx_helper_initialize_packet_io_global()`, then calls `cvmx_pko_initialize_global()`. For each interface, the helper decodes mode from chip model plus GMX/QLM CSRs, enumerates potential ports, lets board policy override the count, probes mode-specific hardware, sets up per-port IPD/PIP tagging/QoS, and configures PKO queues/priorities. After all interfaces are processed, it programs global IPD, PKO, and optional backpressure settings, then optionally enables IPD and packet input. `cvmx_helper_ipd_and_packet_input_enable()` enables IPD, dispatches per-interface enable hooks, enables PKO, and finally applies the CN30XX/CN31XX pass-1 pointer-alignment workaround when needed. Link operations translate the IPD port to interface/index, reject out-of-range ports, then dispatch to the mode-specific helper implementation.

## Dependencies
This file depends on nearly every other helper module, plus FPA/IPD/PIP/PKO APIs, board sysinfo, L2C CSRs, and model-detection macros. It also uses many configuration constants from `cvmx-config.h`.

## Integration Points
It is the central integration layer for all executive networking helpers. Board policy, errata workarounds, interface-specific drivers, and queue configuration all plug into this dispatcher.

## Risks
Mode detection is heavily model- and revision-dependent; mistakes there cascade into wrong probe/enable behavior. The global initialization path mixes hardware programming with policy macros, so build-time configuration strongly affects runtime behavior. The pointer-alignment erratum fix actively injects loopback traffic and manipulates live hardware state, making it a sensitive path.

## Test/Build Signals
Useful signals include the interface summary prints emitted during initialization, any mode/timeout debug messages from lower layers, and successful packet movement after `cvmx_helper_ipd_and_packet_input_enable()`. Exported symbols make this file a core API surface for other Octeon networking code.
