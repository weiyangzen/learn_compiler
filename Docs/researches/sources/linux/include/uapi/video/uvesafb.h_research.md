# Research: sources/linux/include/uapi/video/uvesafb.h

## Purpose
This UAPI header defines the userspace VBE service ABI for `uvesafb`, allowing the kernel framebuffer driver to request BIOS/VBE operations through a helper.

## Important APIs/Data Structures
Constants describe VBE task flags, return status, and helper names. `uvesafb_task` carries registers, buffer addresses, sizes, state, and task ID between kernel and userspace helper.

## Control Flow
The kernel creates a task describing a VBE operation, userspace helper performs the BIOS call or emulation, writes results into the task fields/buffer, and returns status.

## Dependencies
It depends on Linux integer types and the connector/helper infrastructure used by the uvesafb driver and userspace helper.

## Integration Points
It integrates with the `uvesafb` framebuffer driver, the `v86d` helper model, and VBE mode-setting paths.

## Risks
The ABI passes physical/buffer addresses and register state, so size and privilege validation are critical. Incorrect status handling can leave display mode setup partially applied.

## Test/Build Signals
Signals include helper build compatibility, successful VBE mode query/set operations, and expected fallback/error reporting when no helper or unsupported mode is available.
