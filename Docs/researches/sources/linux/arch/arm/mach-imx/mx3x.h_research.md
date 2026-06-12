# Research: sources/linux/arch/arm/mach-imx/mx3x.h

## Purpose
- This header centralizes Freescale/NXP i.MX declarations, constants, or register definitions needed by the machine sources in `mach-imx`.
- Its job is to keep low-level prototypes and bitfield knowledge consistent across the C and assembly files that share the platform implementation.

## Important APIs/Data Structures
- The main API surface is the set of exported prototypes and inline helpers declared here.
- Important compile-time data includes `__MACH_MX3x_H__`, `MX3x_L2CC_BASE_ADDR`, `MX3x_L2CC_SIZE`, `MX3x_AIPS1_BASE_ADDR`, `MX3x_AIPS1_SIZE`, `MX3x_MAX_BASE_ADDR`, `MX3x_EVTMON_BASE_ADDR`, `MX3x_CLKCTL_BASE_ADDR`.

## Control Flow
- The header itself has no runtime control flow; it shapes control flow indirectly by defining which helpers other machine files can call and which register macros they use.
- Preprocessor guards and conditional declarations decide which pieces are visible for a given configuration such as PM, SMP, or CPU idle.

## Dependencies
- It depends on the Linux and ARM headers it includes, notably <asm/irq.h>.
- Downstream dependencies are the sibling machine files that include this header to share low-level contracts.

## Integration Points
- Integration is source-level: translation units in this directory include the header to agree on helper names, register offsets, and machine-specific ABI details.
- Where it exposes `extern` declarations, it also forms part of the internal linkage contract for the directory.

## Risks
- These declarations and register definitions are tightly coupled to other low-level files, so stale prototypes or wrong bit definitions can break boot code without local compiler errors.
- Headers in machine code often encode ABI or register-layout assumptions; changing them requires coordinated updates in every C and assembly user.

## Test/Build Signals
- Successful consumers compiling against these declarations or register macros is the main build signal for this header.
- Because headers do not execute, regressions usually surface as compile-time type mismatches, missing symbols, or offset misuse in low-level code.
