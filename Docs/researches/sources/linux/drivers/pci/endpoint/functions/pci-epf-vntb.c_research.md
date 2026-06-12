# Research: sources/linux/drivers/pci/endpoint/functions/pci-epf-vntb.c

## Purpose
`pci-epf-vntb.c` implements a PCI endpoint function that presents virtual Non-Transparent Bridge behavior between a PCI root-complex host and a virtual PCI/NTB device created inside the endpoint side. It maps control/scratchpad state, doorbells, and memory windows through EPF BARs so NTB clients can use the standard NTB API.

## Important APIs/Data Structures
`struct epf_ntb_ctrl` is the shared control block containing host commands, command status, link status, memory-window address/size, scratchpad layout, and doorbell data/offset fields. `struct epf_ntb` holds the NTB device, owning `pci_epf`, configfs group, memory-window sizes, doorbell state, BAR assignments, shared control pointer, optional polling doorbell memory, allocated EPC outbound windows, and command work.

The driver uses EPF/EPC APIs for BAR memory allocation and programming, outbound address mapping, MSI doorbell allocation, MSI/MSI-X setup, and endpoint header writing. It also implements `struct ntb_dev_ops` for the virtual NTB device and registers a synthetic PCI driver (`pci-vntb`) on a virtual PCI bus.

## Control Flow
Probe allocates `struct epf_ntb`, installs the endpoint header, initializes BAR assignments to `NO_BAR`, and exposes configfs attributes. Bind requires a primary EPC, assigns BARs for control, doorbell, and memory windows, allocates control/scratchpad memory, initializes EPC BARs, registers the virtual PCI NTB driver, and scans a virtual PCI bus.

EPC initialization sets the control/scratchpad BAR, configures interrupts, initializes a doorbell BAR with MSI doorbells if possible or falls back to a polling BAR, creates memory-window BARs, allocates EPC outbound memory for virtual PCI memory windows, writes the endpoint header, and starts a delayed command worker. The worker polls shared control commands from the host: configure/teardown memory windows, update link state, and acknowledge doorbell operations. Doorbell delivery is either interrupt driven through allocated doorbell IRQs or polled from BAR memory.

The virtual PCI driver registers an `ntb_dev`, and NTB ops translate NTB scratchpad, doorbell, link, and memory-window operations into accesses to `struct epf_ntb_ctrl`, atomic doorbell bits, `pci_epc_set_bar()`, and `pci_epc_raise_irq()`.

## Dependencies
The file depends on PCI endpoint core/controller APIs, endpoint MSI doorbell helpers, the NTB subsystem, PCI core virtual bus scanning, workqueues, atomics, configfs, and EPC memory-window allocation. The host side must honor the command protocol in `struct epf_ntb_ctrl`.

## Integration Points
The EPF driver is exposed as `pci_epf_vntb` via configfs. Configfs controls `spad_count`, `db_count`, `num_mws`, individual memory-window sizes, virtual PCI IDs, virtual bus number, and explicit BAR choices. The NTB client side integrates through `ntb_register_device()` and `vntb_epf_ops`; the host side integrates through EPF BARs and PCI interrupts.

## Risks
BAR assignment is constrained by EPC feature reservations and by the number of requested memory windows; optional windows may be reduced if BARs are unavailable. Doorbell handling has two modes with different polling intervals, so latency and semantics differ between MSI-backed and fallback paths. The virtual PCI config space is minimal and synthetic, and the PCI driver/global ID table is modified during bind. Cleanup must reverse workqueue, BAR, IRQ, doorbell, memory, and PCI-driver state in the correct order.

## Test/Build Signals
Build signals include successful linkage against endpoint, MSI doorbell, PCI, and NTB symbols. Runtime signals include configfs creation for `pci_epf_vntb`, successful `pci_register_driver()` for `pci-vntb`, `ntb_register_device()` success, host-observed command status `COMMAND_STATUS_OK`, NTB link events, doorbell callbacks, and memory-window translation through the NTB API.
