# Research: sources/linux/drivers/acpi/apei/einj-cxl.c

## Purpose
This file adds CXL-facing wrappers around the core EINJ engine so CXL code can query supported protocol error types and request port or RCH error injection without knowing EINJ table details.

## Important APIs/data structures
- `einj_cxl_available_error_type_show()` renders supported CXL error types to a `seq_file`.
- `einj_cxl_inject_error()` injects errors against a downstream port by converting PCI topology into SBDF form.
- `einj_cxl_inject_rch_error()` injects RCH-originated errors using an RCRB base address.
- `cxl_dport_get_sbdf()` derives segment/bus/devfn information from a `struct pci_dev`.

## Control flow
- The available-type path calls `einj_get_available_error_type()` and filters the result against the CXL masks.
- Both injection helpers first reject non-CXL types, then call `einj_validate_error_type()`.
- Port injection converts the downstream port to a packed SBDF and forwards to `einj_error_inject()`.
- RCH injection forwards to `einj_cxl_rch_error_inject()` with the memory-style flag combination expected by the EINJ core.

## Dependencies
- Depends on `einj-core.c` exports, PCI core types, and CXL public headers.
- Uses the namespace export mechanism `EXPORT_SYMBOL_NS_GPL(..., "CXL")` to scope symbols to CXL consumers.

## Integration points
- Designed for CXL core/port code rather than user-facing debugfs.
- Reuses `einj_initialized` through `einj_cxl_is_initialized()` so CXL code can detect whether EINJ support came up.

## Risks
- Injection capability is only as accurate as firmware-reported available types.
- SBDF derivation assumes a valid host bridge/domain association.
- Type validation is strict; unsupported or mixed-bit requests fail immediately.

## Test/build signals
- No init path of its own; successful use is implied by working exported calls.
- Build linkage is signaled by the CXL namespace exports and by clean compilation against PCI/CXL headers.
