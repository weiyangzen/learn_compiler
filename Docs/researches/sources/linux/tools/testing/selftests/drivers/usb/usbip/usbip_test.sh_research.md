# Research: sources/linux/tools/testing/selftests/drivers/usb/usbip/usbip_test.sh

## Purpose
Manual-style smoke test for USB/IP host and VHCI workflows against a selected USB bus ID.

## Important APIs/Data Structures
`usbip_host`, `vhci_hcd`, built `src/usbip` and `src/usbipd`, `lsusb -t`, `bind`, `unbind`, `list -l`, `list -r`, `attach`, `detach`, `rmmod`, `modprobe`, and `dmesg` grep.

## Control Flow
The script parses `-b <busid>` and `-p <usbip tools path>`, requires root, loads modules, changes into the tools directory, lists devices, starts `usbipd`, verifies no remote exports, binds/unbinds twice to exercise idempotent paths, attaches from localhost, checks imported ports, detaches valid and invalid ports, removes `usbip_host`, tests bind failure without the module, reloads it, and checks dmesg for match table messages.

## Dependencies
Requires a real USB device bus ID, root, built usbip userspace tools at the supplied path, `lsusb`, kernel USB/IP modules, and localhost networking.

## Integration Points
Exercises kernel usbip host/vhci modules through the in-tree usbip userspace tools.

## Risks
The script mainly prints expectations and does not assert most command results, so regressions can be missed. It can detach or rebind real USB devices and greps global dmesg state.

## Test/Build Signals
Only prerequisite failures and module load failures reliably set nonzero/skip exits; otherwise the operator must inspect printed command output.
