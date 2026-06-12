# Research: sources/linux/drivers/hv/mshv_vtl.h

## Purpose
This UAPI-facing header defines the userspace run buffer for MSHV VTL operations. It packages cancellation, return-action metadata, an exit message buffer, a CPU context area, and return actions into one structure.

## Important APIs/Data Structures
- `struct mshv_vtl_run` contains:
  - `cancel` for userspace/kernel cancellation control.
  - `vtl_ret_action_size` describing returned action payload size.
  - padding for alignment/compatibility.
  - `exit_message[MSHV_MAX_RUN_MSG_SIZE]` for exit information.
  - a union holding `struct mshv_vtl_cpu_context` or a 1024-byte reserved area to preserve space for growth.
  - `vtl_ret_actions[MSHV_MAX_RUN_MSG_SIZE]` for action payloads.

## Control Flow
The header does not implement logic. It defines the memory layout that a VTL run path would share with userspace. The reserved union indicates that the CPU context may grow while keeping userspace ABI compatibility.

## Dependencies
It includes public `linux/mshv.h` for `MSHV_MAX_RUN_MSG_SIZE` and `struct mshv_vtl_cpu_context`, and `linux/types.h` for fixed-width integer types.

## Integration Points
Within the listed subset, no implementation file directly consumes `struct mshv_vtl_run`. It is related to the broader MSHV UAPI surface and would integrate with run/ioctl paths that exchange VTL exit messages, CPU context, and return actions with userspace.

## Risks
Because this is UAPI-visible, structure layout, padding, and reserved space are compatibility-sensitive. Any change to field order or array sizes could break existing userspace. The reserved 1024-byte area is a deliberate ABI guard for future CPU-context growth.

## Test/Build Signals
Build signals are header inclusion and availability of `MSHV_MAX_RUN_MSG_SIZE` and `mshv_vtl_cpu_context` from `linux/mshv.h`. ABI-oriented tests should validate structure size/offset stability and userspace/kernel agreement on buffer layout.
