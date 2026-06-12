# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/polaris10_smumgr.h

## Purpose

This header declares the private data model used by `polaris10_smumgr.c`. It defines Polaris10-specific SMU manager state, power-tune defaults, SCLK range metadata, and the SMC RAM boundary used by the Polaris SMU 7.4 code.

## Important APIs/Data Structures

- `SMC_RAM_END`: defines the upper SRAM limit used by Polaris SMU memory access helpers.
- `struct polaris10_pt_defaults`: stores default power-tune/fuse parameters, including SVI load-line fields, TDC settings, display CAC, and BAPM thermal-gradient matrices sized by SMU74 DTE constants.
- `struct polaris10_range_table`: caches lower and upper transition frequencies for each SCLK PLL range in 10 kHz units.
- `struct polaris10_smumgr`: the backend object assigned to `hwmgr->smu_backend`. It embeds `struct smu7_smumgr` as `smu7_data`, adds Polaris protected-mode state, the cached `SMU74_Discrete_DpmTable`, ULV settings, PM fuse table, SCLK range table, selected power-tune defaults, BIF SCLK table, and MC register table.

The header does not declare public functions. The exported callback table is defined in the C file and referenced from elsewhere by external declarations outside this header.

## Control Flow

This file has no runtime control flow. Its structures are consumed by the Polaris implementation as follows:

- `polaris10_smu_init()` allocates `struct polaris10_smumgr` and stores it in `hwmgr->smu_backend`.
- SMU start and firmware-header processing fill embedded `smu7_data` offsets such as soft registers, DPM table, MC register table, fan table, and ARB table.
- DPM-table initialization and runtime updates mutate `smc_state_table`.
- Power containment code selects `power_tune_defaults` and copies `power_tune_table` to the firmware fuse table.
- SCLK PLL computation fills `range_table`, and PCIe/BIF handling fills `bif_sclk_table`.

## Dependencies

The header includes `pp_endian.h`, `smu74.h`, `smu74_discrete.h`, and `smu7_smumgr.h`. Those dependencies provide endian conversion helpers, SMU74 table schemas, discrete SMU table/fuse structs, and the shared SMU7 backend definition embedded in `struct polaris10_smumgr`.

It also relies on externally visible constants such as `NUM_SCLK_RANGE`, `SMU74_DTE_ITERATIONS`, `SMU74_DTE_SOURCES`, `SMU74_DTE_SINKS`, and `SMU74_MAX_LEVELS_LINK`.

## Integration Points

The main integration point is the ABI between `polaris10_smumgr.c` and any code that treats `hwmgr->smu_backend` as a Polaris backend. Because `struct polaris10_smumgr` embeds `struct smu7_smumgr` as its first field, common SMU7 code can safely cast `hwmgr->smu_backend` to `struct smu7_smumgr *` and access the shared buffer/offset fields.

The header is also an integration point between PowerPlay table parsing and the SMU firmware interface: it names the exact host-side structures used to stage firmware-visible tables before writing them into SMC SRAM.

## Risks

- The embedded `struct smu7_smumgr` being first is important for shared SMU7 casts. Reordering fields would break code that treats a Polaris backend as SMU7 backend state.
- The PM fuse and DPM table members mirror firmware-visible layouts. Type changes can silently break SRAM uploads.
- Array sizes are tied to SMU74 firmware constants; mismatch with firmware headers would cause truncation or overrun in population logic.
- `SMC_RAM_END` duplicates the SMU7 limit name, so consumers must understand which limit applies in each include context.

## Test/Build Signals

Compile-time validation comes from building `polaris10_smumgr.c` and any other user of this header against the SMU74 and SMU7 headers. Runtime validation is indirect: successful Polaris SMU initialization, firmware-header processing, DPM table upload, MC register table initialization, and PM fuse upload all depend on this structure layout being correct.
