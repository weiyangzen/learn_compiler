# Research: sources/linux/tools/testing/nvdimm/acpi_nfit_test.c

## Purpose
This file provides ACPI NFIT-specific test hooks for the nvdimm harness. It stamps the module with a test watermark and overrides Intel shutdown status handling for deterministic dirty-shutdown behavior.

## Important APIs/data structures
- `nfit_test_watermark(acpi_nfit)` emits the harness watermark for the ACPI NFIT module.
- `nfit_intel_shutdown_status(struct nfit_mem *nfit_mem)` is a strong override definition.
- The override sets `NFIT_MEM_DIRTY_COUNT` in `nfit_mem->flags` and assigns `dirty_shutdown = 42`.

## Control flow
When linked into the `nfit` test module, this strong definition replaces the normal shutdown-status behavior. Driver code that asks for Intel shutdown status receives deterministic test state.

## Dependencies
The file depends on Linux module/printk headers, `watermark.h`, and `nfit.h` for `struct nfit_mem` and NFIT flag definitions.

## Integration points
`Kbuild` appends this object to `nfit-y` alongside real ACPI NFIT driver objects. It integrates with tests that validate dirty-shutdown reporting without needing real platform firmware state.

## Risks
The hard-coded value `42` is intentionally synthetic; tests must not treat it as hardware-derived. If the production driver changes the shutdown-status API or flag semantics, this override can drift.

## Test/build signals
Build success confirms the override signature still matches the production symbol. Runtime evidence is the NFIT memory object reporting `NFIT_MEM_DIRTY_COUNT` and dirty-shutdown count `42`.
