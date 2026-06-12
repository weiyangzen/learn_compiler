# Research: sources/linux/include/linux/isa-dma.h

## Purpose
This header exposes ISA DMA architecture definitions and the x86 32-bit PCI/ISA bridge bug indicator.

## Important APIs and Data Structures
It includes `asm/dma.h`. When both `CONFIG_PCI` and `CONFIG_X86_32` are enabled, it declares external `isa_dma_bridge_buggy`; otherwise the macro `isa_dma_bridge_buggy` is constant zero.

## Control Flow
ISA DMA users check `isa_dma_bridge_buggy` to decide whether special handling is needed for buggy PCI/ISA bridge DMA behavior.

## Dependencies
The header depends on architecture DMA definitions and PCI/x86 32-bit configuration flags.

## Integration Points
It integrates legacy ISA DMA users with architecture-specific DMA channel definitions and platform quirk handling.

## Risks
Disabled configurations always report no bridge bug. Code must not attempt to assign to `isa_dma_bridge_buggy` unless it is the external variable form.

## Test/Build Signals
Builds should cover x86 32-bit PCI and nonmatching platforms. Runtime validation is platform-specific and should exercise ISA DMA transfers on affected bridge hardware.
