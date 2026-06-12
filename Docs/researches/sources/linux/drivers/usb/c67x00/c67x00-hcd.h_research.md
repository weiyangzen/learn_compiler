# Research: sources/linux/drivers/usb/c67x00/c67x00-hcd.h

## Purpose
This header defines the C67X00 host-controller private state, bandwidth constants, conversion helpers, and cross-file function declarations shared by the C67x00 platform, HCD, and scheduler implementation.

## Important APIs and Data Structures
`struct c67x00_hcd` contains the HCD lock, owning SIE, low-speed port bitmap, URB counters, four transfer lists keyed by pipe type, bandwidth accounting, TD list, frame bandwidth limit, chip memory allocation pointers, scheduler work, endpoint-disable completion, and frame tracking. Bandwidth constants define total frame budget, default EOT, standard and isochronous max frame bandwidth, and periodic bandwidth policy. Inline helpers convert between `struct usb_hcd` and `struct c67x00_hcd`.

## Control Flow
The header does not execute control flow itself, but it establishes the interfaces: `c67x00_hcd_probe()` and `c67x00_hcd_remove()` are called by the common platform driver; URB and endpoint functions are called by USB HCD core; scheduler functions are called by the HCD interrupt and lifecycle paths.

## Dependencies
It depends on kernel lists, spinlocks, USB core, USB HCD core, and internal C67x00 definitions from `c67x00.h`. It assumes Linux pipe constants range from 0 through 3 and enforces that with a preprocessor check on `PIPE_BULK`.

## Integration Points
This header is the contract between `c67x00-drv.c`, `c67x00-hcd.c`, `c67x00-sched.c`, and low-level support. The HCD private structure is allocated by USB core according to `hcd_priv_size` and then interpreted through these helpers.

## Risks
Changing list indexes or pipe assumptions can corrupt transfer scheduling. Bandwidth constants directly affect scheduler behavior and isochronous deadlines. The header exposes internal fields broadly across C67x00 files, so invariants depend on disciplined cross-file use.

## Test and Build Signals
Build signals include successful compilation of all C67x00 objects and the `PIPE_BULK` sanity check. Runtime validation should observe sane bandwidth accounting, no list corruption across transfer types, and endpoint-disable completion during active URB teardown.
