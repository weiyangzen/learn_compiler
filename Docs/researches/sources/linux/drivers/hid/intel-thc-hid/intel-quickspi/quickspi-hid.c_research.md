# Research: sources/linux/drivers/hid/intel-thc-hid/intel-quickspi/quickspi-hid.c

## Purpose
Provides the Linux HID low-level driver glue for QuickSPI devices, registering HID devices, parsing report descriptors, servicing raw report requests, and injecting input reports.

## Important APIs/data structures
Defines `quickspi_hid_ll_driver` callbacks for parse/start/stop/open/close/power/raw_request. Exports `quickspi_hid_probe()`, `quickspi_hid_remove()`, and `quickspi_hid_send_report()`. Uses `struct hid_device` and shared `struct quickspi_device`.

## Control flow
Probe allocates a HID device, sets PCI bus metadata and descriptor-derived IDs, associates the QuickSPI private device, and calls `hid_add_device()`. Parse submits the stored report descriptor to HID core. Raw requests resume runtime PM, dispatch GET/SET report to protocol helpers, then autosuspend. Receive paths pass input reports to HID core via `hid_input_report()`.

## Dependencies
Depends on Linux HID/input/PM runtime APIs, `quickspi-dev.h`, and `quickspi-hid.h`. The protocol prototypes are available through `quickspi-dev.h` including `quickspi-protocol.h`.

## Integration points
Called by `pci-quickspi.c` after report descriptor retrieval. Protocol code supplies raw GET/SET behavior, and PCI IRQ handling supplies input data.

## Risks
No output_report callback is registered, so output reports must flow through raw SET report paths. Unsupported raw request types log but return default `0`. Remove assumes `hid_dev` is valid and not concurrently used.

## Test/build signals
Build validates HID callback signatures. Runtime signals include HID parse/add success, feature/input raw requests working, and input reports reaching HID consumers.
