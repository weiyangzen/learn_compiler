# Research: sources/linux/drivers/infiniband/sw/rdmavt/vt.h

## Purpose
`vt.h` is the internal umbrella header for RDMAVT implementation files. It pulls together subsystem headers and defines common logging macros and port-number conversion.

## Important APIs/Data Structures
It includes RDMA/RDMAVT types and local subsystem headers for PD, QP, AH, MR, SRQ, multicast, mmap, CQ, and MAD. It defines `rvt_pr_info`, `rvt_pr_warn`, `rvt_pr_err`, `rvt_pr_err_ratelimited` and the underlying `__rvt_pr_*` macros, plus inline `ibport_num_to_idx`.

## Control Flow
There is no runtime control flow except the inline port conversion. The logging macros evaluate driver callback `get_pci_dev` and `rvt_get_ibdev_name` at call sites.

## Dependencies
The file depends on `<rdma/rdma_vt.h>`, Linux PCI device logging, all local RDMAVT subsystem headers, and `rvt_dev_info::driver_f.get_pci_dev`.

## Integration Points
Most RDMAVT source files include this header for shared subsystem declarations and logging. `ibport_num_to_idx` is used where IB core 1-based port numbers index RDMAVT 0-based arrays.

## Risks
Logging macros assume `get_pci_dev` is valid and returns a usable PCI device. The simple `port_num - 1` conversion assumes callers have already validated port numbers. Because this header includes many subsystem headers, it can amplify include cycles or rebuild scope.

## Test/Build Signals
Successful RDMAVT compilation validates include ordering. Runtime logging during registration and errors validates device-name and PCI-device access. Port query tests exercise the port-index helper indirectly.
