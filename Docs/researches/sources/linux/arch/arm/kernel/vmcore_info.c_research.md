# Research: sources/linux/arch/arm/kernel/vmcore_info.c

## Purpose
- Publishes ARM-specific crash dump metadata so vmcore consumers know whether the kernel used LPAE page tables.

## Important APIs/Data Structures
- Key C entry points include arch_crash_save_vmcoreinfo.

## Control Flow
- Control flow is file-local and centers on the exported helper functions declared above.

## Dependencies
- Direct dependencies include linux/vmcore_info.h.

## Integration Points
- Feeds the generic vmcore metadata stream with ARM-specific configuration state during crash capture.

## Risks
- The main risk is architecture-specific behavior that is only exercised on the matching ARM core or board family.

## Test/Build Signals
- Compile-time behavior depends on symbols such as CONFIG_ARM_LPAE.
- The only architecture-specific build signal is the `CONFIG_ARM_LPAE` guarded `VMCOREINFO_CONFIG(ARM_LPAE)` emission.
