# Research: sources/linux/include/uapi/linux/atmbr2684.h

## Purpose
`atmbr2684.h` defines the RFC 2684 bridged/routed Ethernet-over-ATM backend ABI.

## Important APIs/Data Structures
Constants define media types, routed flag, inbound/outbound FCS modes, VC/LLC encapsulation, and routed/bridged payload modes. `struct atm_newif_br2684` creates a new logical interface. `struct br2684_if_spec` identifies an interface by number or name. `struct atm_backend_br2684` attaches a VC to an interface with encapsulation and payload settings. `struct br2684_filter` and `br2684_filter_set` support filtering. `BR2684_SETFILT` sets filters.

## Control Flow
Userspace creates a BR2684 network interface, attaches ATM VCs through the backend interface, configures encapsulation and payload mode, and optionally applies filters.

## Dependencies
The header includes `linux/types.h`, `linux/atm.h`, and `linux/if.h` for ATM types and interface-name length.

## Integration Points
It integrates br2684ctl-style tools, ATM backend selection, and Linux network interfaces carrying bridged or routed traffic over ATM.

## Risks
Encapsulation and payload-mode mismatch can prevent interop. Interface selection by name or number must be validated, and filter configuration can silently drop traffic if wrong.

## Test/Build Signals
Signals include userspace tool compilation, new-interface creation tests, VC attach tests with VC and LLC encapsulation, routed/bridged payload tests, and filter set/get behavior.
