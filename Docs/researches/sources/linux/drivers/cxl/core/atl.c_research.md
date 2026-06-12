# Research: sources/linux/drivers/cxl/core/atl.c

## Purpose
Implements PRM-backed address translation logic for CXL roots, specifically enabling AMD platform firmware to translate endpoint DPA/HPA information into system physical address ranges when normalized addressing is in use.

## Important APIs/data structures
- `prm_cxl_dpa_spa_guid`: identifies the ACPI PRM handler used for translation.
- `struct prm_cxl_dpa_spa_data`: packed firmware-call payload.
- `prm_cxl_dpa_spa()`: issues the PRM handler to translate a DPA value.
- `cxl_prm_setup_root()`: root-decoder callback that derives translated ranges, interleave ways, and granularity.
- `cxl_setup_prm_address_translation()`: installs the callback into a `cxl_root` when platform/firmware support exists.

## Control flow
`cxl_setup_prm_address_translation()` checks that the CXL root corresponds to an ACPI0017 host and that the PRM handler is supported, then installs `translation_setup_root`. Later, when root setup needs translation, `cxl_prm_setup_root()` validates assumptions about normalized addressing, translates the HPA range endpoints through firmware, aligns them to 256 MB boundaries, infers interleave ways and granularity by probing translated addresses, marks the decoder as locked and normalized-addressing-aware, and updates the region context with the translated SPA range.

## Dependencies
- ACPI PRM infrastructure and AMD firmware support.
- PCI device information from associated CXL memdev endpoints.
- CXL core region/decoder types from `core.h` and `cxlmem.h`.

## Integration points
- Exported as `cxl_setup_prm_address_translation` in the `"CXL"` namespace.
- Called from `cxl_acpi_probe()` to extend root behavior when platform translation is available.

## Risks
- The path is firmware-specific and assumes PRM support plus PCI-backed endpoints.
- Unsupported interleave layouts, translation failures, or inability to infer granularity all degrade to `-ENXIO`.
- The code intentionally locks decoders when normalized addressing is detected because the current kernel cannot fully reprogram such endpoints.

## Test/build signals
- Build signal is `CONFIG_CXL_ATL` plus successful linkage into `cxl_core`.
- Runtime signal is installation of the translation callback and debug logs showing translated HPA->SPA ranges.
- No selftests are present in the file.
