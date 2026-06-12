# Research: sources/linux/drivers/comedi/drivers/ni_labpc_pci.c

## Purpose
This file is the PCI transport wrapper for the NI PCI-1200 Lab-PC variant. It sets up the NI MITE BAR window, maps MMIO, and then hands control to the shared Lab-PC core.

## Important APIs/data structures
- `labpc_pci_boards[]` provides the single supported board description.
- `labpc_pci_mite_init()` temporarily maps BAR0 and programs the MITE window register so BAR1 device registers become accessible.
- `labpc_pci_auto_attach()` performs PCI resource enablement, MITE setup, BAR1 mapping, and `labpc_common_attach()`.
- `labpc_pci_detach()` pairs `labpc_common_detach()` with PCI teardown.

## Control flow
- PCI probe calls `comedi_pci_auto_config()`.
- Auto-attach selects the board metadata, enables PCI resources, initializes the MITE mapping, maps BAR1 into `dev->mmio`, and invokes `labpc_common_attach()` with the PCI IRQ and `IRQF_SHARED`.
- Detach reverses that ordering through the common layer and `comedi_pci_detach()`.

## Dependencies
- Depends on `comedi_pci.h` for PCI resource handling.
- Depends on `ni_labpc.h` and, transitively, on `ni_labpc_common.c`.
- Embeds a small MITE setup sequence similar to other NI PCI drivers in this subset.

## Integration points
- Registered as `labpc_pci` with one PCI ID (`0x161`).
- Supplies MMIO transport to the shared Lab-PC core, which detects `dev->mmio` and switches accessors accordingly.

## Risks
- BAR0 is only used transiently for MITE programming; if that programming model changes, the common core never gets usable BAR1 MMIO.
- This wrapper is thin and relies on the shared Lab-PC attach path for almost all behavior, so bugs there affect PCI identically.

## Test/build signals
- Build signal: compact PCI Comedi module with one PCI ID.
- Runtime signal: attach requires both MITE window setup and BAR1 MMIO mapping before common attach can run.
- No direct tests exist; validation is whether the common Lab-PC subdevices appear and operate correctly on PCI resources.
