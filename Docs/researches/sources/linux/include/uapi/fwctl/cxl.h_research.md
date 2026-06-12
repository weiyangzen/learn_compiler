# Research: sources/linux/include/uapi/fwctl/cxl.h

## Purpose
`cxl.h` defines the CXL mailbox payloads carried over the generic fwctl RPC ioctl. It lets userspace issue selected CXL firmware mailbox commands while preserving CXL feature command layouts.

## Important APIs/Data Structures
`struct fwctl_rpc_cxl` is the input RPC message. Its header carries `opcode`, `flags`, `op_size`, and reserved padding, followed by a union of CXL feature mailbox inputs such as `cxl_mbox_get_sup_feats_in`, `cxl_mbox_get_feat_in`, and `cxl_mbox_set_feat_in`. `struct fwctl_rpc_cxl_out` returns output `size`, device `retval`, and either a typed supported-features output or a flexible raw payload.

## Control Flow
Userspace discovers a CXL fwctl device through `FWCTL_INFO`, builds a `fwctl_rpc` whose input points to `struct fwctl_rpc_cxl`, and receives `struct fwctl_rpc_cxl_out` through the generic output buffer. The CXL opcode and feature-specific union member determine the mailbox operation.

## Dependencies
The header includes `linux/types.h`, `linux/stddef.h`, and `cxl/features.h`. It depends on `__struct_group` and flexible array conventions to keep header subobjects and raw payloads ABI-safe.

## Integration Points
It connects the fwctl character-device ABI to the CXL mailbox feature ABI. CXL management utilities can share the same feature structure definitions used by other CXL UAPI code.

## Risks
Reserved fields must remain zero for forward compatibility. Variable output payload sizing requires careful userspace allocation. Device `retval` is distinct from ioctl errno, so callers must check both.

## Test/Build Signals
Signals include UAPI compilation with `cxl/features.h`, size/alignment checks for the grouped headers, and runtime fwctl tests for supported-feature, get-feature, set-feature, short-buffer, and unsupported-opcode cases.
