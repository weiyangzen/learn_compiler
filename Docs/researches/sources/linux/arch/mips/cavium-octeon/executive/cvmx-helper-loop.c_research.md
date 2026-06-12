# Research: sources/linux/arch/mips/cavium-octeon/executive/cvmx-helper-loop.c

## Purpose
Supports the dedicated loopback packet interface mode, where packets circulate internally rather than through an external PHY or MAC.

## Important APIs/Data Structures
- `__cvmx_helper_loop_probe(int interface)`: discovers/configures the loop interface and returns the fixed port count.
- `__cvmx_helper_loop_enable(int interface)`: enable hook for the generic helper framework.
- The file programs `CVMX_PIP_PRT_CFGX` and `CVMX_IPD_SUB_PORT_FCS` CSRs and uses helper IPD-port numbering.

## Control Flow
Probe assumes exactly four loop ports. It walks each port, translates interface/port to IPD port number, disables minimum and maximum frame length error reporting in PIP, then clears `port_bit2` in `CVMX_IPD_SUB_PORT_FCS` so loopback traffic keeps its FCS. The enable hook is intentionally a no-op and simply returns success because the probe-side setup is sufficient for this interface type.

## Dependencies
Depends on helper IPD-port translation and PIP/IPD register definitions. The surrounding helper framework determines when this path is reachable by decoding interface mode.

## Integration Points
`cvmx-helper.c` dispatches loop-mode probing and enabling through this file. PKO port mapping also treats loop interfaces specially when assigning pipeline identifiers.

## Risks
The implementation hardcodes four ports and does not perform hardware capability checks. It assumes loopback traffic should bypass normal FCS stripping and frame-length validation, which is appropriate for internal testing but could hide malformed-packet issues if reused elsewhere.

## Test/Build Signals
There are no explicit logs or return-code distinctions beyond success. Validation is mostly behavioral: loop packets should circulate without min/max frame errors, and the generic helper stack should record four loop ports for the interface.
