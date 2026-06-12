# Research: sources/linux/drivers/pci/pcie/tlp.c

## Purpose

This file provides shared PCIe TLP log handling for error reporting paths. It calculates log lengths for AER and DPC contexts, reads TLP header and prefix log DWORDs from PCI config space into `struct pcie_tlp_log`, and formats that log for kernel diagnostics.

## Important APIs and Data Structures

- `aer_tlp_log_len()` returns the number of DWORDs in an AER TLP header/prefix log.
- `dpc_tlp_log_len()` is compiled under `CONFIG_PCIE_DPC` and returns the DPC RP PIO log size without the implementation-specific register.
- `pcie_read_tlp_log()` fills `struct pcie_tlp_log` from config-space offsets.
- `pcie_print_tlp_log()` formats logged DWORDs through `dev_printk()`.
- `struct pcie_tlp_log` contains `dw[]`, prefix accessors, `header_len`, and the `flit` marker used by these routines.

## Control Flow

For AER, `aer_tlp_log_len()` treats `PCI_ERR_CAP_TLP_LOG_FLIT` as authoritative and extracts `PCI_ERR_CAP_TLP_LOG_SIZE`; otherwise it returns the standard four header DWORDs plus the device's maximum E-E prefix count when prefix logging is present. DPC length calculation subtracts the implementation-specific log register when the DPC log size includes it.

`pcie_read_tlp_log()` clamps the requested length to the destination array, clears the output structure, and reads standard header DWORDs from `where` followed by prefix DWORDs from `where2`. Any config read error is converted through `pcibios_err_to_errno()`. The recorded header length is the full TLP length in Flit mode and fixed to four DWORDs in non-Flit mode until a parser can determine the true header length.

`pcie_print_tlp_log()` always emits the first four header DWORDs. In Flit mode it appends additional logged header DWORDs up to `header_len`; in non-Flit mode it appends E-E prefixes until the first zero prefix entry.

## Dependencies

The file depends on PCI config access, AER/DPC register definitions, bitfield helpers, array sizing, and printk formatting. It uses `dev->eetlp_prefix_max`, which is configured during PCI device setup when E-E Prefix support is discovered.

## Integration Points

AER code can call `aer_tlp_log_len()` and `pcie_read_tlp_log()` when capturing error records. DPC code can call `dpc_tlp_log_len()` under `CONFIG_PCIE_DPC`. Both can use `pcie_print_tlp_log()` to produce consistent kernel logs for captured TLP headers.

## Risks

Non-Flit `header_len` is hard-coded to four DWORDs, so consumers cannot infer exact non-Flit header size from this structure alone. Prefix printing treats a zero prefix as the terminator, which may omit later entries if a valid zero-valued prefix representation is possible. The print buffer is sized for expected maximum header data and should be revisited if `struct pcie_tlp_log` grows or new log formats exceed the current assumptions.

## Test and Build Signals

Build signals include successful compilation with and without `CONFIG_PCIE_DPC`. Runtime signals are AER or DPC kernel logs that show `TLP Header` and optional `TLP Header (Flit)` text. Unit-style coverage would mock config reads, verify length clamping, read-offset sequencing between `where` and `where2`, and formatting differences between Flit and non-Flit logs.
