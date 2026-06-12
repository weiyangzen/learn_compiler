# Research: sources/linux/arch/mips/loongson2ef/common/cs5536/cs5536_pci.c

## Purpose
- Provides the central dispatch layer that maps CS5536 PCI function numbers to per-function virtual support modules.

## Important APIs/Data Structures
- `vsm_conf_write[]` and `vsm_conf_read[]` tables bind function indices such as ISA, IDE, ACC, OHCI, and EHCI to handler callbacks.
- `cs5536_pci_conf_write4()` and `cs5536_pci_conf_read4()` validate function and register alignment before invoking the selected handler.

## Control Flow
- The read/write helpers reject out-of-range functions, enforce dword-aligned config accesses, and either return zero / `0xffffffff` or forward to the relevant emulation routine.

## Dependencies
- Depends on `cs5536_pci.h` callback typedefs and `cs5536_vsm.h` declarations for the ISA/IDE/ACC/OHCI/EHCI register handlers.

## Integration Points
- Sits below the Loongson PCI ops layer, letting generic PCI config transactions reach CS5536 subfunctions without direct hardware config space.

## Risks
- Function index skew or incomplete handler tables would misroute config transactions; unsupported offsets are intentionally quiet, which can hide missing emulation.

## Test/Build Signals
- The file is exercised when the southbridge is enumerated; a healthy signal is that the CS5536 appears as multiple PCI functions with stable config-space values.
