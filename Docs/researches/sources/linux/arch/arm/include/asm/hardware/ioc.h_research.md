# Research: sources/linux/arch/arm/include/asm/hardware/ioc.h

## Purpose
Chance to keep IOC_BASE in a register.

## Important APIs/Data Structures
- This header is primarily declarative; consumers mostly use macros, enums, typedefs, or struct layout rather than calling functions declared directly here.
- There are no major C structure definitions in this header; the main API surface is encoded in constants and macros.
- Notable macros or constants include `__ASMARM_HARDWARE_IOC_H`, `ioc_readb`, `ioc_writeb`, `IOC_CONTROL`, `IOC_KARTTX`, `IOC_KARTRX`, `IOC_IRQSTATA`, `IOC_IRQREQA`, and 32 more.

## Control Flow
- The compile-time shape is stable; most consumers see the same declarations regardless of configuration.
- The header itself has little runtime logic; downstream code supplies the control flow using the constants and declarations defined here.

## Dependencies
- The header is mostly self-contained and expects basic kernel or ARM types to already be available from includers.

## Integration Points
- Integration is hardware-facing: SoC support code and low-level drivers map these bit definitions onto MMIO registers or cache-controller programming sequences.

## Risks
- The contract is tightly coupled to hardware-defined bit layouts, so stale constants or mismatched register programming can fail silently.

## Test/Build Signals
- Header guard `__ASMARM_HARDWARE_IOC_H` is the first inclusion-sanity signal for the file.
- There are no explicit self-test hooks in the header; confidence comes from successful ARM builds that exercise the relevant configuration branches.
- The interface is split between C-only, assembler, or kernel-only consumers, so compile coverage needs to include each intended inclusion mode.
