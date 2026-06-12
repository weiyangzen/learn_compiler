# Research: sources/linux/arch/openrisc/kernel/vmlinux.h

## Purpose
Small linker-assist header that names the OpenRISC vmlinux output format conventions for the final image build.

## Important APIs/Data Structures
- macros/constants: `__OPENRISC_VMLINUX_H_`

## Control Flow
The file has no runtime control flow of its own; its effect comes from the constants, type layouts, or declarations that downstream code consumes.

## Dependencies
- Dependencies are primarily the architecture headers and generic kernel declarations that include this contract.

## Integration Points
- Acts as a shared contract or build artifact consumed by adjacent architecture sources.
- Hooks into generic kernel subsystems such as scheduling, tracing, MM, clockevents, device tree, or module loading depending on the specific entry points in this file.

## Risks
Headers like this are easy to treat as inert, but small constant or inline-helper changes can silently desynchronize assembly, C, and userspace assumptions.

## Test/Build Signals
Build confidence mostly comes from inclusion by the architecture sources that consume these declarations and from successful compilation of those users.
