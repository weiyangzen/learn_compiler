# Research: sources/linux/drivers/staging/octeon/ethernet-util.h

## Purpose
Provides small inline helpers for converting Octeon hardware packet pointers and port numbers.

## Important APIs/Data Structures
`cvm_oct_get_buffer_ptr()` converts a `union cvmx_buf_ptr` to the original packet-buffer base. `INTERFACE()` maps an IPD port to a logical interface, treating the POW virtual port specially. `INDEX()` maps a port to its interface-local index.

## Control Flow
The helpers are inline. `INTERFACE()` panics on illegal hardware port mappings after delegating to CVMX helper APIs.

## Dependencies
Depends on CVMX physical pointer conversion and helper interface mapping functions, plus `CVMX_PIP_NUM_INPUT_PORTS`.

## Integration Points
Used by core, RX, TX, RGMII, SPI, and MDIO paths for CSR addressing and buffer ownership.

## Risks
Incorrect pointer `back` values corrupt buffer-base recovery. `INTERFACE()` panics rather than returning an error for invalid ports, so callers must validate port sources.

## Test/Build Signals
RX/TX paths should recover skb back-pointers correctly and program CSRs for the expected interface/index on each registered port.
