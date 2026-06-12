# Research: sources/linux/drivers/pci/switch/switchtec.c

## Purpose
This file implements the Microsemi/Microchip Switchtec PCIe switch management driver. It exposes `/dev/switchtecN` character devices, sysfs information attributes, MRPC command submission, event polling/control ioctls, interrupt handling, DMA MRPC support, and PCI probe/remove for multiple Switchtec generations.

## Important APIs and Data Structures
- Module parameters: `max_devices`, `use_dma_mrpc`, and `nirqs`.
- `switchtec_class` is the device class exported for Switchtec management devices.
- `struct switchtec_user` tracks one open file's MRPC state, command payload, completion waitqueue, event counter, and kref.
- `enum mrpc_state` models `IDLE`, `QUEUED`, `RUNNING`, `DONE`, and `IO_ERROR`.
- `switchtec_fops` implements open, release, read, write, poll, and ioctl.
- Ioctl helpers cover flash information, partition information, event summary/control, PFF-to-port, and port-to-PFF mappings.
- `switchtec_pci_tbl` matches many gen3, gen4, gen5, and PCI100x device IDs.

## Control Flow
Probe allocates `struct switchtec_dev`, initializes character-device state, enables the PCI device, maps BAR0 into MRPC and GAS register windows, discovers partition/PFF topology, optionally allocates coherent DMA MRPC memory, allocates MSI/MSI-X/virtual vectors, enables events, then registers the cdev/device.

MRPC write validates payload size and privileged GAS commands, copies command/data from userspace, queues the request, and starts hardware submission if no command is active. Completion arrives through an interrupt-scheduled work item or timeout work. Completion reads status, return code, and output data from DMA or MMIO, wakes the file's waitqueue, and starts the next queued command. Read waits for completion, returns return code plus data, resets the file state, and maps hardware status to Linux errors.

Event interrupt handling detects MRPC completion, checks link-state counters, masks occurred events with IRQ enabled, increments `event_cnt`, and wakes pollers. Ioctls use MMIO register mappings to summarize or control event state and query flash/PFF topology.

## Dependencies
The driver depends on `linux/switchtec.h`, `linux/switchtec_ioctl.h`, PCI core, DMA APIs, char-device APIs, waitqueues, workqueues, IRQ allocation, MMIO accessors, and nospec array-index hardening. It can request `ntb_hw_switchtec` for bridge-class devices.

## Integration Points
Userspace talks through `/dev/switchtecN`, ioctls, poll events, and sysfs attributes such as firmware/product/partition fields. The PCI core invokes probe/remove. NTB-related code may use `switchtec_class` or link notifier fields in `struct switchtec_dev` declared by the public Switchtec headers.

## Risks
The char-device ABI depends on strict state transitions per open file. MRPC queue cleanup must handle device removal, firmware resets, timeout work, and pending user waits without use-after-free. MMIO register layout differs by generation; wrong `gen` handling returns unsupported data or reads wrong offsets. Event masking changes device IRQ enable bits. Privilege checks only special-case GAS MRPC commands, so ABI review should consider command coverage.

## Test/Build Signals
Build requires `CONFIG_PCI_SW_SWITCHTEC`. Runtime signals include successful module load, `/dev/switchtecN` creation, sysfs attribute reads, MRPC command/read completion, poll `EPOLLPRI` on events, event-control ioctls, DMA MRPC enablement when supported, and clean wakeups/errors after device removal.
