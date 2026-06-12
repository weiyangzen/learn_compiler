# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_isa.c

## Purpose
- Implements PCI configuration-space emulation for the CS5536 ISA bridge, including local BAR management and a fixup that keeps southbridge MMIO permanently enabled for the MFGPT timer path.

## Important APIs/Data Structures
- Static tables `divil_msr_reg[]`, `soft_bar_flag[]`, `sb_msr_reg[]`, `bar_space_range[]`, and `bar_space_len[]` describe the six ISA bridge BAR spaces.
- `pci_isa_write_bar()` and `pci_isa_read_bar()` translate BAR operations into DIVIL and SB MSR programming.
- `pci_isa_write_reg()` and `pci_isa_read_reg()` emulate the bridge's PCI config-space semantics.
- `cs5536_isa_mmio_always_on()` is attached through `DECLARE_PCI_FIXUP_CLASS_EARLY`.

## Control Flow
- The file can enable or disable DIVIL local BAR decoding globally, then uses per-BAR helpers to either answer probe masks or program actual I/O windows into both native LBAR and RCONF state.
- Config-write handling covers I/O enable, status/error-flag acknowledgment, cache-line size, BAR writes, UART interrupt routing, and a fixup register that enables abort/parity error reporting.
- Config-read handling synthesizes standard bridge header fields and exposes current BAR state.
- An early PCI fixup forces `dev->mmio_always_on = 1` so temporary MMIO disablement cannot deadlock the MFGPT interrupt path.

## Dependencies
- Depends on Linux PCI core plus the CS5536 MSR helper headers.

## Integration Points
- This is the root of ISA-bridge virtualization for CS5536 and also protects the timer subsystem by pinning bridge MMIO availability.

## Risks
- BAR and interrupt-routing emulation here affects several legacy southbridge functions at once.
- The explicit `mmio_always_on` fixup exists to avoid a system hang, which indicates that regressions in this area are severe rather than cosmetic.

## Test/Build Signals
- Validation signals include correct ISA bridge PCI enumeration, stable timer interrupts, and absence of hangs caused by transient southbridge MMIO disablement.
