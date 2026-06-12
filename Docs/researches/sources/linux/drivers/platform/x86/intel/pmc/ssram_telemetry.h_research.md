# Research: sources/linux/drivers/platform/x86/intel/pmc/ssram_telemetry.h

## Purpose
`ssram_telemetry.h` declares the public PMC SSRAM telemetry structure and lookup API used by the PMC core driver to obtain discovered PMC device IDs and PWRM base addresses.

## Important APIs/Data Structures
- `struct pmc_ssram_telemetry` contains `u16 devid` and `u64 base_addr`.
- `pmc_ssram_telemetry_get_pmc_info()` copies discovered information for a requested PMC index into a caller-provided structure.

## Control Flow
The header has no runtime control flow. It defines the contract implemented in `ssram_telemetry.c`: callers pass a PMC index and receive either discovered PMC information or an error such as not-ready, invalid index, or missing device.

## Dependencies
The header depends on fixed-width kernel integer types being available in including translation units. It uses a traditional include guard and does not include other headers itself.

## Integration Points
`core.c` includes this header and uses the exported function during SSRAM initialization. `ssram_telemetry.c` includes it to define the implementation and export the GPL symbol.

## Risks
The API exposes only device ID and base address, so all map selection and MMIO length validation remain the caller's responsibility. The index space is implicit and must stay aligned with `enum pmc_index`/`MAX_NUM_PMC` in `core.h`.

## Test/Build Signals
Build coverage comes from both `core.c` and `ssram_telemetry.c` compiling against the declaration. Runtime validation is indirect: SSRAM-capable platforms should initialize multi-PMC support without falling back to legacy primary mapping.
