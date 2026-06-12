# Research: sources/linux/arch/arm/include/asm/mach/arch.h

## Purpose
Defines the ARM machine-layer interface for `arch.h`, allowing board or platform code to plug machine-specific behavior into generic ARM code.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- Important data structures include structs `tag`, `pt_regs`, `smp_operations`, `machine_desc`.
- Notable macros or constants include `smp_ops`, `smp_init_ops`, `for_each_machine_desc`, `MACHINE_START`, `MACHINE_END`, `DT_MACHINE_START`.
- Extern symbols referenced or declared here include `machine_desc`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_SMP`, `CONFIG_ZONE_DMA`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- Direct includes are `linux/types.h`, `linux/reboot.h`.
- Struct-level dependencies visible here include `tag`, `pt_regs`, `smp_operations`, `machine_desc`; some are full definitions while others are forward declarations used to keep coupling low.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_SMP`, `CONFIG_ZONE_DMA`.

## Integration Points
- Integration is platform-facing: machine descriptors, board support code, and early boot setup consume this interface to attach platform-specific behavior to generic ARM paths.
- Key integration hooks visible in this file are `machine_desc`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- Address-space interpretation is sensitive here; mixing physical, virtual, DMA, or MMIO addresses incorrectly would produce subtle breakage.

## Test/Build Signals
- This file does not expose a conventional self-named include guard, so safe inclusion depends more on include discipline and the surrounding build context.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 2 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
