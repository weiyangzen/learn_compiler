# Research: sources/linux/drivers/ata/ahci.h

## Purpose
`ahci.h` is the shared contract for the AHCI driver family in this directory. It defines AHCI register offsets, bitfields, host/port capability flags, DMA layout structures, the central `struct ahci_host_priv` and `struct ahci_port_priv`, and the function prototypes that let PCI and platform wrappers reuse the same generic AHCI logic.

## Important APIs/Data Structures
- Register layout enums: host registers (`HOST_CAP`, `HOST_CTL`, `HOST_PORTS_IMPL`, `HOST_CAP2`) and per-port registers (`PORT_CMD`, `PORT_SCR_*`, `PORT_FBS`, `PORT_DEVSLP`).
- Capability and interrupt bit definitions: `HOST_CAP_*`, `HOST_CAP2_*`, `PORT_IRQ_*`, `PORT_CMD_*`, `PORT_FBS_*`.
- Driver-private flags: `AHCI_HFLAG_*` encode controller quirks and behavior overrides.
- `struct ahci_cmd_hdr` and `struct ahci_sg`: on-wire/in-memory command list and scatter-gather descriptor formats.
- `struct ahci_em_priv`: enclosure-management LED/software-activity state per PMP slot.
- `struct ahci_port_priv`: per-port DMA buffers, FIS receive area, FBS state, interrupt mask, and EM state.
- `struct ahci_host_priv`: shared host-private object carrying flags, MMIO base, capabilities, clock/reset/regulator/PHY handles, optional start/stop-engine overrides, IRQ hooks, and platform-private data.
- Inline helpers: `ahci_ignore_port()`, `__ahci_port_base()`, `ahci_port_base()`, `ahci_nr_ports()`.
- Prototypes for shared operations such as `ahci_do_softreset()`, `ahci_do_hardreset()`, `ahci_qc_issue()`, `ahci_host_activate()`, and `ahci_handle_port_intr()`.

## Control Flow
This header does not contain the host-control flow itself, but it defines the data and callback boundaries every AHCI implementation follows. A typical probe path allocates or fills `struct ahci_host_priv`, sets flags and platform data, chooses `ata_port_info`, then calls the generic helpers declared here to save capabilities, reset the controller, initialize ports, and activate the host. Runtime flows use `start_engine`, `stop_engine`, reset helpers, and per-port MMIO offsets computed by the inline helpers.

## Dependencies
- Linux PCI, libata, clock, regulator, PHY, and bit-manipulation headers.
- The generic implementations live in libahci and the AHCI source files in this directory.
- Any platform driver that uses `struct ahci_host_priv` must obey the contracts documented by these fields and function prototypes.

## Integration Points
- All listed `.c` files in this subset include `ahci.h`.
- `AHCI_SHT()` is the common way these drivers instantiate a `scsi_host_template` compatible with libata.
- Platform wrappers customize behavior by filling `hpriv->plat_data`, `hpriv->flags`, `hpriv->start_engine`, `hpriv->stop_engine`, `hpriv->irq_handler`, and optional per-port ops.
- The `phys[]` flexible array and `ahci_ignore_port()` helper are key integration points for platform wrappers that map PHY resources 1:1 to SATA ports.

## Risks
- This header is ABI-like within the driver family: field-order or semantic changes in `struct ahci_host_priv` or `struct ahci_port_priv` can break multiple drivers at once.
- Bit definitions feed directly into MMIO sequences; incorrect edits would corrupt controller programming across the whole AHCI stack.
- The flexible-array relationship between `nports` and `phys[]` assumes careful allocation and port masking; misuse can cause out-of-bounds access in platform drivers.

## Test/Build Signals
- There are no standalone tests here; the signal is broad successful compilation of all AHCI drivers that include this header.
- The large number of exported prototypes and shared macros make build breakage immediate if the contract drifts.
- Runtime validation comes from correct controller enumeration, DMA descriptor programming, reset handling, and interrupt processing in the consuming `.c` files.
