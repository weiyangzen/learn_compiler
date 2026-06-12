# Research: sources/linux/drivers/cxl/core/ras.c

## Purpose
`ras.c` implements CXL Reliability, Availability, and Serviceability handling for the core driver. It maps RAS register blocks on ports and dports, consumes firmware-reported CPER protocol errors, traces correctable and uncorrectable events, and connects PCI AER callbacks to CXL-specific error handling.

## Important APIs/Data Structures
- `struct cxl_ras_capability_regs` snapshots used for CPER and trace emission.
- Exported setup/handling APIs:
  - `cxl_cper_handle_prot_err()`
  - `devm_cxl_dport_rch_ras_setup()`
  - `devm_cxl_port_ras_setup()`
  - `cxl_cor_error_detected()`
  - `cxl_error_detected()`
- Internal helpers:
  - trace translators for port vs memdev, correctable vs uncorrectable errors
  - `header_log_copy()` for the 512-byte RAS header log
  - `cxl_handle_cor_ras()` and `cxl_handle_ras()` for register-based status collection/clear
- Workqueue glue:
  - `DECLARE_WORK(cxl_cper_prot_err_work, ...)`
  - init/exit via `cxl_ras_init()` and `cxl_ras_exit()`

## Control Flow
- CPER path: firmware pushes protocol-error records into a FIFO outside this file; `cxl_ras_init()` registers a work item, and `cxl_cper_prot_err_work_fn()` drains queued records via `cxl_cper_handle_prot_err()`.
- `cxl_cper_handle_prot_err()` resolves the reporting PCI function from segment/bus/device/function, classifies whether it is a port or endpoint-style agent, and then emits the matching tracepoint. Port errors use the PCI device directly; endpoint errors first map back to a `cxl_memdev` whose parent is the reported PCI device.
- Setup path: `devm_cxl_port_ras_setup()` and `devm_cxl_dport_ras_setup()` validate that component RAS capability discovery succeeded, then map the component RAS registers into per-port/per-dport register sets.
- RCH-specific setup goes through `devm_cxl_dport_rch_ras_setup()`, which also maps RCRB AER registers and disables root-command interrupts when native AER is enabled.
- Runtime error handling uses:
  - `cxl_handle_cor_ras()` to read and clear correctable status, then trace it.
  - `cxl_handle_ras()` to read uncorrectable status, compute first-error semantics, copy the header log, trace, clear status, and report whether reset is needed.
- PCI error callbacks:
  - `cxl_cor_error_detected()` handles correctable errors and optionally RCH downstream-port errors.
  - `cxl_error_detected()` handles serious AER channel states, may release the memdev driver, and returns the PCI recovery disposition.

## Dependencies
- PCI/AER infrastructure and PCI error recovery states.
- CXL event transport helpers (`cxl_cper_*`) and tracepoints from `trace.h`.
- `cxlmem.h`, `cxlpci.h`, and `core.h` for memdev/device topology and register-map access.
- `ras_rch.c` for RCH AER mapping and interrupt suppression.

## Integration Points
- Consumed by PCI-facing CXL memdev drivers as their AER callback implementation.
- Consumes CPER protocol-error work registration hooks from the CXL event subsystem.
- Produces trace events consumed by `tracefs` / perf tooling through `trace.h`.
- Relies on per-port register mappings established during core topology setup.

## Risks
- Error handling often runs under degraded hardware conditions; missing parent-driver state or disappearing devices aborts logging.
- First-error computation depends on status-bit semantics and the RAS control register; stale or partially cleared hardware state could skew reporting.
- `cxl_error_detected()` may drop the memdev driver to protect the system; recovery behavior is intentionally conservative and can disable functionality.
- Correct register mapping is prerequisite; absent `ras_base` silently disables handling.

## Test/Build Signals
- Exported symbols indicate active use by external CXL PCI drivers.
- The file is instrumentation-heavy: tracepoints, debug logs, and warnings provide strong runtime visibility during fault injection.
- `cxl_ras_init()`/`cxl_ras_exit()` are invoked from `port.c` core init/exit, so build integration is mandatory for the CXL core.
