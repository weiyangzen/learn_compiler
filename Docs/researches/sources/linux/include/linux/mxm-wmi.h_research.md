# Research: sources/linux/include/linux/mxm-wmi.h

## Purpose
This header declares the MXM WMI helper interface used for GPU adapter-related WMI calls. It provides constants for adapter identifiers and functions to query/support MXM WMI methods.

## Important APIs/Data Structures
- `MXM_MXDS_ADAPTER_0`, `MXM_MXDS_ADAPTER_1`, and `MXM_MXDS_ADAPTER_IGD` identify discrete and integrated adapters for MXDS/MXMX calls.
- `mxm_wmi_call_mxds(int adapter)` invokes the MXDS WMI method.
- `mxm_wmi_call_mxmx(int adapter)` invokes the MXMX WMI method.
- `mxm_wmi_supported()` reports whether MXM WMI support is available.

## Control Flow
Consumers first check support, then call MXDS or MXMX with an adapter identifier. The actual WMI method dispatch is implemented outside this header.

## Dependencies
The header has no explicit includes in this subset, but uses `bool`, which must be available through normal include ordering or compiler context.

## Integration Points
It connects GPU/display drivers or platform code to firmware-provided MXM WMI methods. The backing implementation integrates with the kernel WMI subsystem.

## Risks
Both discrete adapter constants are defined as `0x0` in this header, so callers must understand the firmware method semantics rather than assuming unique IDs. Calls on unsupported systems must be gated by `mxm_wmi_supported()` or handle failure from the implementation.

## Test/Build Signals
Build coverage comes from consumers and the MXM WMI implementation. Runtime signals include support detection on systems with and without MXM WMI, successful method calls for integrated/discrete adapters, and failure behavior for unsupported adapter values.
