# Research: sources/linux/arch/mips/include/asm/vpe.h

## Purpose
Defines the data structures and control hooks for MIPS VPE/TC management, including module loading and execution on secondary virtual processing elements. It is the public contract for the VPE loader/control subsystem.

## Important APIs/Data Structures
Callable surface: `vpe_notify`, `release_vpe`, `release_progmem`, `vpe_run`, `cleanup_tc`, `vpe_module_init`, `vpe_module_exit`, `vpe_start`, `vpe_stop`, `vpe_free`. Key structs: `struct vpe`, `struct list_head`, `struct tc`, `struct vpe_notifications`, `struct vpe_control`, `struct file_operations`. Key enums: `enum vpe_state`, `enum tc_state`. Prominent macros/constants: `VPE_MODULE_NAME`, `VPE_MODULE_MINOR`, `P_SIZE`, `MAX_VPES`.

## Control Flow
The header is partly declarative but exposes a state-machine driven subsystem: `enum vpe_state` and `enum tc_state` track lifecycle, and functions such as `vpe_run`, `vpe_start`, `vpe_stop`, and `cleanup_tc` coordinate program memory, notification, and execution on remote processing contexts.

## Dependencies
Direct dependencies: `linux/init.h`, `linux/list.h`, `linux/smp.h`, `linux/spinlock.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by the MIPS MT/VPE subsystem, module loader paths, and any user-visible control interface exposing VPE management.

## Risks
High because it spans CPU management, executable memory, and module lifecycle. State mismatches can leak program memory or leave secondary contexts wedged.

## Test/Build Signals
Build behavior depends on `CONFIG_MIPS_VPE_LOADER_TOM`, `CONFIG_MIPS_VPE_LOADER_MT`. Extern or inline entry points exposed here include `vpe_notify`, `release_vpe`, `release_progmem`, `vpe_run`, `cleanup_tc`, `vpe_module_init`, `vpe_module_exit`, `vpe_start`.
