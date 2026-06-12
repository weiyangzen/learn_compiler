# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-pko.c

## Purpose
Implements executive support for the Packet Output (PKO) hardware: global initialization, per-port/queue configuration, enable/disable/shutdown, CN68XX-specific port mapping, and simple rate limiting.

## Important APIs/Data Structures
- Internal helpers `__cvmx_pko_int()`, `__cvmx_pko_iport_config()`, `__cvmx_pko_queue_alloc_o68()`, `__cvmx_pko_port_map_o68()`, and `__cvmx_pko_chip_init()`.
- Public lifecycle APIs: `cvmx_pko_initialize_global()`, `cvmx_pko_enable()`, `cvmx_pko_disable()`, and `cvmx_pko_shutdown()`.
- Configuration and shaping APIs: `cvmx_pko_config_port()`, `cvmx_pko_rate_limit_packets()`, and `cvmx_pko_rate_limit_bits()`.

## Control Flow
Global init programs the command-buffer pool/size in `CVMX_PKO_REG_CMD_BUF`, runs chip-specific setup, and on older chips compresses PKO internal queue memory when the configured queue count is low. CN68XX setup diverges heavily: it first invalidates all iport mappings, then maps each physical port to interface-specific interrupt/eid/pipe values and allocates one queue per iport through the command-queue layer. On other chips, `cvmx_pko_config_port()` validates the port and queue range, enforces contiguous static-priority queues if used, converts abstract priorities into `qos_mask` bitmaps, initializes a command queue per output queue, obtains its buffer pointer, and writes the PKO queue-pointer CSRs. Shutdown walks every queue, resets it to an illegal port, shuts down the command queue, and issues a PKO reset. Rate-limiting APIs compute token rates from CPU clock and write port-rate CSRs.

## Dependencies
Depends on helper interface/port translation, command queues, FPA output buffers, sysinfo clock rate, and PKO CSR definitions. CN68XX mode also depends on newer iport pointer CSRs.

## Integration Points
The generic helper stack calls `cvmx_pko_initialize_global()`, `cvmx_pko_config_port()`, and later `cvmx_pko_enable()`. Interface-specific link logic, especially RGMII, interacts with PKO queue QoS settings while changing live link speed.

## Risks
Queue setup is sensitive to priority encoding, command-queue allocation, and per-model CSR layouts. Static-priority validation is strict and rejects sparse layouts. Shutdown assumes no outstanding activity. CN68XX mode follows a substantially different configuration model, so bugs there are isolated from older PKO paths.

## Test/Build Signals
The file emits detailed `cvmx_dprintf()` errors for invalid ports, queues, priorities, and command-queue failures. Functional validation includes successful command queue creation, correct queue-to-port mapping, and traffic honoring configured packet/bit rate limits.
