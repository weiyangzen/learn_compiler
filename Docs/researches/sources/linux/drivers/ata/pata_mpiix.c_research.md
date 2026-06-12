# Research: sources/linux/drivers/ata/pata_mpiix.c

## Purpose
- Supports the Intel MPIIX bridge-integrated ATA function, which is configured from PCI space but decoded at legacy ISA IDE addresses.
- Keeps MPIIX-specific legacy quirks isolated from libata core logic, especially the need to retime the active device on each command issue.

## Important APIs and Data Structures
- Register constants around `IDETIM` plus flags like `IORDY`, `PPE`, `FTIM`, `ENABLED`, and `SECONDARY` define the MPIIX control model.
- `mpiix_set_piomode()` computes PIO timing bits and writes them into the shared `IDETIM` register while remembering which device’s timing is currently loaded in `ap->private_data`.
- `mpiix_qc_issue()` reloads timing when the next command targets the other device.
- `mpiix_pre_reset()` checks the single enable bit before allowing standard libata reset.

## Control Flow
- PCI probe begins in `mpiix_init_one()`, which allocates a one-port host, verifies that the ATA function is enabled in `IDETIM`, chooses legacy primary or secondary command/control/IRQ addresses based on the `SECONDARY` bit, maps those IO ports, and activates the host with shared IRQ support.
- PIO mode setup writes one device’s timing at a time, because the hardware shares timing state and implicitly leaves the nonselected device at PIO0-safe behavior.
- Immediately before each command, `mpiix_qc_issue()` checks whether the device to be accessed matches the currently loaded timing and, if not, reloads the mode with `mpiix_set_piomode()` before calling `ata_sff_qc_issue()`.

## Dependencies
- Depends on PCI config access for setup and timing programming, but uses legacy IO port mapping for actual taskfile access.
- Relies on libata SFF helpers rather than PCI IDE BAR plumbing because the controller is not presented as a standard PCI IDE function.

## Integration Points
- Integrates with libata through `ATA_PIO_SHT(DRV_NAME)`, custom `qc_issue`, and a standard `pci_driver`.
- Integrates with firmware state by trusting MPIIX’s legacy enable and channel-select bits rather than reconfiguring the bridge globally.

## Risks
- The hardware only has one timing bank for the active device, so command issue must always keep the loaded timing coherent with device selection.
- The driver deliberately avoids generic PCI disable semantics because MPIIX is a multifunction bridge; mishandling removal or PM could destabilize unrelated functions.
- ThinkPad/PCMCIA interactions mentioned in the file header reflect real topology-sensitive cases where the secondary decode is repurposed elsewhere.

## Test/Build Signals
- Build success should include legacy IO mapping and PM resume support through generic libata helpers.
- Runtime signals are correct identification of primary vs. secondary decode, successful probe only when the ATA function is enabled, and stable mixed-master/slave timing reloads.
- There are no selftests; validation requires hardware where both legacy channel selection and per-command timing flips matter.
