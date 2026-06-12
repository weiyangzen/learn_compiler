# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000_pcie.c

## Purpose
This file implements the PCIe-backed CPP provider for NFP6000-family devices. It multiplexes limited PCIe BAR windows onto internal CPP targets, configures reserved BARs for MSI-X/explicit access, and supplies the `nfp_cpp_operations` callbacks used by the generic CPP core.

## Important APIs/Data Structures
Key private structures are `struct nfp6000_pcie`, `struct nfp_bar`, `struct nfp6000_area_priv`, and `struct nfp6000_explicit_priv`. The exported constructor is `nfp_cpp_from_nfp6000_pcie()`. The operation table `nfp6000_pcie_ops` wires area allocation/acquire/read/write and explicit transaction methods into `nfp_cpp_from_operations()`.

## Control Flow
Probe enters through `nfp_cpp_from_nfp6000_pcie()`, validates the interface from the PCIe DSN, initializes wait queues and locks, calls `enable_bars()`, then creates a generic CPP handle. Area access flows through `nfp6000_area_init()`, `nfp6000_area_acquire()`, `nfp6000_area_read()` or `nfp6000_area_write()`, and `nfp6000_area_release()`. Unaligned or unsuitable accesses are redirected to explicit CPP transactions via `nfp_cpp_explicit_read()` and `nfp_cpp_explicit_write()`.

## Dependencies
The file depends on Linux PCI, IO mapping, locking, wait queue, and raw MMIO helpers. It consumes device parameters from `nfp_dev_info`, CPP identifiers from `nfp_cpp.h`, target width decoding from `nfp_target_pushpull()`, and register definitions from `nfp6000/nfp6000.h`.

## Integration Points
It is the low-level bridge beneath `nfp_cppcore.c`. Higher layers never manipulate PCIe BARs directly; they allocate CPP areas or explicit handles, and this file maps those requests onto hardware BAR configuration registers.

## Risks
BAR scarcity, refcounting errors, and wait/wakeup ordering can cause failed or stalled CPP access. Width and alignment decisions are hardware-sensitive, especially the fallback path to explicit access. Device-ID-specific CSR offsets and explicit BAR group limits must remain consistent with ASIC capabilities.

## Test/Build Signals
Build coverage requires the NFP PCIe driver path and headers for PCI/MMIO APIs. Runtime signals include probe logs for reserved/free BARs, interface validation failures, ioremap failures, and CPP read/write errors through upper-layer resource or NSP operations.
