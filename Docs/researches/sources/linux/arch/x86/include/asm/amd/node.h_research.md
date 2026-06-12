# Research: sources/linux/arch/x86/include/asm/amd/node.h

## Purpose
This header centralizes AMD node-level helper APIs such as node-function PCI lookup and SMN register access.

## Important APIs/Data Structures
- Constants `MAX_AMD_NUM_NODES` and `AMD_NODE0_PCI_SLOT`.
- `amd_node_get_func(u16 node, u8 func)` maps a node/function pair to a PCI device.
- `amd_num_nodes()` derives total AMD nodes from topology helpers.
- `amd_smn_read()`, `amd_smn_write()`, and `amd_smn_hsmp_rdwr()` are the SMN access APIs.
- `smn_read_register()` is a small helper intended for polling loops.

## Control Flow
- With `CONFIG_AMD_NODE`, callers get real SMN declarations.
- Without it, inline stubs return `-ENODEV`.
- `smn_read_register()` hardcodes node 0 and returns either the register value or the negative error code.

## Dependencies
- Depends on PCI types and x86 topology helpers.

## Integration Points
- Shared by AMD platform code that needs node-local PCI or SMN access, including the HSMP path called out in comments.

## Risks
- The helper interface is narrow and assumes topology helpers accurately reflect node count.
- The `smn_read_register()` helper conflates value and error in an `int`, which is convenient for polling but easy to misuse.

## Test/Build Signals
- Build coverage across `CONFIG_AMD_NODE` states matters.
- Runtime validation is successful SMN access and stable node-function discovery on AMD systems.
