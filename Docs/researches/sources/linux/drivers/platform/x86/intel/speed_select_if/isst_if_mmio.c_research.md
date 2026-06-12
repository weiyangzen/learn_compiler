# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/isst_if_mmio.c

## Purpose
Implements the PCI/MMIO Speed Select transport for direct reads and writes to SST-related register ranges such as RAPL priority registers.

## Important APIs/Data Structures
`struct isst_mmio_range` describes valid register windows per PCI device id. `struct isst_if_device` stores PCI device, mapped base, and supported ranges. `isst_if_mmio_rd_wr()` is the common callback registered for `ISST_IF_DEV_MMIO`.

## Control Flow
Probe matches supported PCI ids, enables the device, maps BAR memory, selects the range table, stores private data, and registers the MMIO callback. IOCTL dispatch validates requested offset against range data, obtains the target PCI device for the CPU, reads or writes MMIO, and stores write commands for resume. Suspend unregisters the callback and resume re-registers it then replays common saved commands.

## Dependencies
Uses PCI driver infrastructure, BAR mapping, common SST CPU-to-PCI lookup and command storage, MMIO accessors, and PM callbacks.

## Integration Points
Provides MMIO command handling behind `/dev/isst_interface` for the user-facing SST tool stack. Shares command batching, open control, and resume replay with the common module.

## Risks
Range validation is the main guard against arbitrary MMIO access; adding device ids requires correct range tables. Callback registration changes across suspend/resume can make ioctl availability transient. Resume replay depends on storing only writes that should persist.

## Test/Build Signals
Build requires PCI and common SST definitions. Runtime signals include callback registration, correct rejection of out-of-range offsets, MMIO read/write ioctl behavior, and restoration of writes across resume.
