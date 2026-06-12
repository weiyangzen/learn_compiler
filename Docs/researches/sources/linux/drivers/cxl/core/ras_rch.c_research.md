# Research: sources/linux/drivers/cxl/core/ras_rch.c

## Purpose
`ras_rch.c` contains RCH-specific error handling helpers for CXL Root Complex integrated endpoints / downstream-port style topologies. It maps RCRB-based AER capability blocks, disables root-command interrupts, snapshots AER state with MMIO-safe accesses, and routes detected downstream-port errors into generic CXL RAS handlers.

## Important APIs/Data Structures
- Exported / externally used helpers:
  - `cxl_dport_map_rch_aer(struct cxl_dport *dport)`
  - `cxl_disable_rch_root_ints(struct cxl_dport *dport)`
  - `cxl_handle_rdport_errors(struct cxl_dev_state *cxlds)`
- Internal helpers:
  - `cxl_rch_get_aer_info()` copies `struct aer_capability_regs` with 32-bit `readl()` accesses and clears status registers.
  - `cxl_rch_get_aer_severity()` classifies the captured AER state into `AER_FATAL`, `AER_NONFATAL`, or `AER_CORRECTABLE`.

## Control Flow
- Setup begins with `cxl_dport_map_rch_aer()`: translate RCRB base to the AER extended capability offset with `cxl_rcrb_to_aer()`, then map the AER register block through `devm_cxl_iomap_block()`.
- `cxl_disable_rch_root_ints()` is a one-time policy step that clears the root-command interrupt enable bits if the RCH port exposes AER MMIO registers.
- Runtime handling starts in `cxl_handle_rdport_errors()`. It:
  - finds the owning CXL port and matching downstream port for the given device state,
  - snapshots the RCH AER capability registers,
  - determines error severity,
  - prints generic PCI AER diagnostics,
  - delegates correctable status to `cxl_handle_cor_ras()` or uncorrectable status to `cxl_handle_ras()` using the dport’s mapped CXL RAS block.

## Dependencies
- PCI AER register definitions and severity enums.
- `core.h` / `cxlmem.h` for `struct cxl_dport`, `struct cxl_dev_state`, and topology lookup helpers.
- `regs.c` for `cxl_rcrb_to_aer()` and MMIO mapping helpers.
- `ras.c` for the shared `cxl_handle_cor_ras()` / `cxl_handle_ras()` logic.

## Integration Points
- Called from `ras.c` when a memdev is marked as `rcd`/RCH-backed.
- Setup is triggered from `devm_cxl_dport_rch_ras_setup()` in `ras.c`.
- Bridges PCI-style AER reporting from RCRB space into the standard CXL trace and status-clearing paths.

## Risks
- AER capability discovery depends on the RCRB contents being readable and well-formed.
- The severity decision mixes raw status and mask registers; incorrect mask state could suppress or misclassify errors.
- Status registers are cleared after snapshot; failures in downstream trace/handling after that point lose the original hardware state.
- The code assumes the mapped dport AER block and CXL RAS block belong to the same hardware path.

## Test/Build Signals
- Small, focused file with no module boilerplate; its validation signal is runtime behavior through AER logs and CXL tracepoints.
- Uses `pci_print_aer()` plus generic RAS helpers, so system-level fault injection and AER-enabled hardware are the main verification routes.
