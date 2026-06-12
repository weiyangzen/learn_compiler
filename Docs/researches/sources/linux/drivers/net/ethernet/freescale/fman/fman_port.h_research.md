# Research: sources/linux/drivers/net/ethernet/freescale/fman/fman_port.h

## Purpose
Declares the public FMan port API and parameter structures used by FMan MAC/Ethernet drivers to configure Rx and Tx ports without exposing the internal register-level implementation.

## Important APIs/data structures
The opaque `struct fman_port` represents a hardware port. `struct fman_port_rx_params` carries Rx error/default/PCD queue IDs and external buffer pools. `struct fman_port_non_rx_params` carries Tx/non-Rx error and default queue IDs. `union fman_port_specific_params` and `struct fman_port_params` wrap these for `fman_port_config()`. The header also maps FMan frame descriptor error bits into `FM_PORT_FRM_ERR_*` constants.

## Control flow
Callers bind a port device with `fman_port_bind()`, configure it with `fman_port_config()`, optionally adjust prefix content with `fman_port_cfg_buf_prefix_content()`, then initialize hardware with `fman_port_init()`. After initialization, callers can toggle runtime state with `fman_port_enable()` and `fman_port_disable()` and query QMan channel, hash offset, timestamp, or backing device.

## Dependencies
Includes `fman.h` for FMan types, frame descriptor error constants, buffer-prefix content, and external buffer pool definitions. It intentionally hides register block details that live in `fman_port.c`.

## Integration points
`mac.h` includes this header and stores two `struct fman_port *` handles per MAC. DPAA Ethernet and FMan MAC code rely on this header to keep port configuration independent from MAC type.

## Risks
The API encodes a lifecycle contract but not with types: callers can pass the wrong parameter union for a port type or call functions out of order, leaving validation to `fman_port.c`. Error constants mirror FMan descriptor bits, so drift in `fman.h` semantics would affect users.

## Test/build signals
Compilation verifies that FMan core definitions are available. Functional signals are successful consumers of `fman_port_config()` and `fman_port_init()` plus correct timestamp/hash-offset retrieval when prefix content requests those fields.
