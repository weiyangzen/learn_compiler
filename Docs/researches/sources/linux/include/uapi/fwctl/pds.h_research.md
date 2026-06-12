# Research: sources/linux/include/uapi/fwctl/pds.h

## Purpose
`pds.h` defines AMD/Pensando PDS-specific fwctl information and RPC payloads. It describes capability bits and the in/out payload pointers used to query or send firmware operations.

## Important APIs/Data Structures
`struct fwctl_info_pds` returns a firmware capability bitmap. `enum pds_fwctl_capabilities` names query and send capabilities. `struct fwctl_rpc_pds` contains nested `in` and `out` records: operation code, endpoint, reserved fields, payload length, and aligned payload pointer on input, plus firmware return value and output payload metadata.

## Control Flow
Userspace discovers a PDS fwctl device, checks query/send capability bits, fills the input half of `fwctl_rpc_pds`, and passes it through generic `FWCTL_RPC`. The kernel/device fills the output half, including firmware return code and output payload length.

## Dependencies
The header only includes `linux/types.h` and depends on `fwctl.h` for the outer ioctl envelope and device type.

## Integration Points
It integrates PDS firmware command transport with the common fwctl security and dispatch model. Management utilities consume this header to form endpoint-specific payloads.

## Risks
The in/out structure contains userspace payload pointers, so length validation and reserved-field zeroing are important. Query and send capabilities must be enforced consistently by both tools and driver.

## Test/Build Signals
Useful tests include UAPI compilation, info-payload size checks, query-only and send-capability gating, short output-buffer behavior, reserved-field rejection, and firmware-return-code propagation.
