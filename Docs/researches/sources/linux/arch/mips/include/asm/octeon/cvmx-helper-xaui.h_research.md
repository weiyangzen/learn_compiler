# Research: sources/linux/arch/mips/include/asm/octeon/cvmx-helper-xaui.h

## Purpose
Declares the XAUI-specific helper callbacks that plug high-speed multi-lane interfaces into the generic Octeon packet-I/O bring-up flow.

## Important APIs/Data Structures
- `__cvmx_helper_xaui_probe(int interface)` detects the presence and port count for a XAUI interface.
- `__cvmx_helper_xaui_enumerate(int interface)` exposes the logical port count separately from probe.
- `__cvmx_helper_xaui_enable(int interface)` performs XAUI bring-up.
- `__cvmx_helper_xaui_link_get` and `__cvmx_helper_xaui_link_set` adapt XAUI link state to `union cvmx_helper_link_info`.

## Control Flow
The sequence matches the other interface helpers: discovery while the interface is down, enumeration, then enablement once global packet input is available and packet output has not yet been activated. After bring-up, link state is queried and applied through the standardized get/set path, letting the generic helper layer manage XAUI ports with the same orchestration used for other media.

## Dependencies
- Depends on the generic helper header for `union cvmx_helper_link_info`.
- Implicitly depends on QLM/SerDes tuning and errata handling, which are intentionally kept outside this public declaration file.
- Requires an implementation that understands how XAUI maps onto Octeon interface numbering and MAC configuration.

## Integration Points
- Selected by `cvmx_helper_interface_get_mode` / helper dispatch when an interface resolves to XAUI.
- Connects the generic helper state machine to high-speed lane bring-up and steady-state link maintenance.

## Risks
- XAUI usually couples MAC setup with multi-lane SerDes state, so a simple enable prototype hides a large amount of hardware sequencing risk.
- Link get/set paths must agree with the physical lane state; reporting a nominal `link_info` that does not reflect actual XAUI training can mislead the rest of the network stack.

## Test/Build Signals
- The build signal is mostly that helper users compile against the declarations.
- Runtime verification is successful lane training, correct reported link speed/duplex, and functioning packet I/O over the XAUI interface after enable.
