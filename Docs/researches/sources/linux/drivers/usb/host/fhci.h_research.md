# Research: sources/linux/drivers/usb/host/fhci.h

## Purpose
`fhci.h` is the shared internal contract for the Freescale QUICC Engine FHCI host-controller driver. It defines hardware register/PRAM layouts, packet and TD status flags, core FHCI private data structures, queue helpers, logging macros, and cross-file prototypes used by the FHCI composite object.

## Important APIs/Data Structures
- Hardware constants cover USB clock rate, PRAM size, QE USB mode/command/event bits, bus-mode bits, endpoint register fields, and FHCI frame-budget constants.
- Packet flags (`PKT_*`) describe software packet state such as PID, token type, dummy packet, CRC behavior, low-speed, and host-command metadata.
- TD status constants (`USB_TD_*`) represent software-normalized transfer state and error classes shared by scheduler, queue, and descriptor code.
- Hardware PRAM structs `struct fhci_pram` and `struct fhci_ep_pram` map QE USB parameter RAM.
- `struct fhci_hcd` is the HCD-private top-level state.
- `struct fhci_usb` is the low-level controller state used by scheduler and TD code.
- `struct ed`, `struct td`, `struct packet`, `struct urb_priv`, `struct endpoint`, `struct fhci_time_frame`, `struct virtual_root_hub`, and `struct fhci_controller_list` define all major FHCI software queues.
- Inline helpers provide HCD/private conversion, frame-number readout, logging, and pointer FIFO operations based on `kfifo`.

## Control Flow
The header does not execute controller flow itself, but it defines how the FHCI modules cooperate. `fhci-hcd.c` owns `struct fhci_hcd` lifecycle and creates `struct fhci_usb`. `fhci-sched.c` constructs TDs from URBs, schedules ED lists into `struct fhci_time_frame`, and submits `struct packet` objects. `fhci-tds.c` maps packet objects to QE hardware descriptors and confirms them. `fhci-q.c` moves TDs among ED/frame/done lists and completes URBs. `fhci-hub.c` exposes `struct virtual_root_hub` state to the USB hub core.

## Dependencies
The header includes Linux kernel, spinlock, interrupt, kfifo, I/O, USB, USB HCD, GPIO descriptor, and Freescale QE headers. It depends on SoC definitions for `struct qe_usb_ctlr`, QE clocks, QE pins, and MURAM-related register structures. Optional debug prototypes are enabled by `CONFIG_FHCI_DEBUG`.

## Integration Points
- Included by all FHCI implementation files in this work item.
- Its prototypes bind the FHCI composite object together and make build ordering visible in `drivers/usb/host/Makefile`.
- `struct hc_driver` callbacks in `fhci-hcd.c` are declared here when implemented elsewhere.
- The queue helpers abstract pointer storage in `kfifo` for packet and dummy-buffer queues in endpoint-zero code.

## Risks
- Hardware layout structs and endian annotations must match QE USB microcode expectations; structure drift can break hardware access.
- Many fields are shared across interrupt, timer, tasklet, and USB-core contexts; locking discipline is implicit and enforced by caller convention rather than the type system.
- The fixed `MAX_EDS`/`MAX_TDS` and frame-budget constants affect runtime capacity and scheduling behavior.
- Several software state fields are reset by memset in descriptor recycling; adding fields requires checking all init/recycle paths.

## Test/Build Signals
This header is compiled into every FHCI object and is selected through `CONFIG_USB_FHCI_HCD`; `CONFIG_FHCI_DEBUG` adds debugfs-specific prototypes/stubs. Build validation should cover FHCI with and without debug enabled. Runtime validation should exercise all shared states: root hub, ED/TD allocation, frame scheduling, hardware packet confirmation, completion, and port state transitions.
