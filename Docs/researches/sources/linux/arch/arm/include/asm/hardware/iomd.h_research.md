# Research: sources/linux/arch/arm/include/asm/hardware/iomd.h

## Purpose
Chance to keep IOC_BASE in a register.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASMARM_HARDWARE_IOMD_H`, `iomd_readb`, `iomd_readl`, `iomd_writeb`, `iomd_writel`, `IOMD_CONTROL`, `IOMD_KARTTX`, `IOMD_KARTRX`, and 102 more.
- Extern symbols referenced or declared here include `vram_half_sam`.

## Control Flow
- Compile-time control flow is heavily shaped by `CONFIG_ARCH_RPC`, which means different ARM build profiles see different declarations, stubs, or inline paths.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.
- Inline loop or retry logic is present, so correctness depends on the surrounding synchronization rules and on hardware state eventually changing as expected.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.
- Build-time dependencies are dominated by ARM feature flags such as `CONFIG_ARCH_RPC`.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.
- Key integration hooks visible in this file are `vram_half_sam`; matching implementations or consumers elsewhere in the ARM tree are required for the contract to matter at runtime.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASMARM_HARDWARE_IOMD_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- There are 1 distinct `CONFIG_*` references in the file, which makes multi-config build coverage more important than unit-style testing.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
