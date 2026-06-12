# Research: sources/linux/arch/mips/include/asm/txx9/tx4927pcic.h

## Purpose
Defines the TX4927 PCI controller register semantics and exported support routines. It provides a dense set of status/config bit definitions used to program and diagnose the host bridge.

## Important APIs/Data Structures
Callable surface: `tx4927_pcic_setup`, `tx4927_report_pcic_status`, `tx4927_dump_pcic_settings`, `tx4927_pcierr_interrupt`. Key structs: `struct tx4927_pcic_reg`, `struct pci_controller`. Prominent macros/constants: `TX4927_PCIC_G2PSTATUS_ALL`, `TX4927_PCIC_G2PSTATUS_TTOE`, `TX4927_PCIC_G2PSTATUS_RTOE`, `TX4927_PCIC_PCISTATUS_ALL`, `TX4927_PCIC_PBACFG_FIXPA`, `TX4927_PCIC_PBACFG_RPBA`, `TX4927_PCIC_PBACFG_PBAEN`, `TX4927_PCIC_PBACFG_BMCEN`, `TX4927_PCIC_PBASTATUS_ALL`, `TX4927_PCIC_PBASTATUS_BM`, `TX4927_PCIC_G2PMnGBASE_BSDIS`, `TX4927_PCIC_G2PMnGBASE_ECHG`.

## Control Flow
The header is mainly declarative, but its bit masks drive setup code, status decoding, settings dumps, and PCI error IRQ handling.

## Dependencies
Direct dependencies: `linux/pci.h`, `linux/irqreturn.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Used by TX4927 PCI host code, diagnostics, and board-level PCI error wiring.

## Risks
Bitfield mistakes here mis-handle bus errors or host-bridge windows, often causing opaque PCI enumeration failures.

## Test/Build Signals
Extern or inline entry points exposed here include `tx4927_pcic_setup`, `tx4927_report_pcic_status`, `tx4927_dump_pcic_settings`, `tx4927_pcierr_interrupt`.
