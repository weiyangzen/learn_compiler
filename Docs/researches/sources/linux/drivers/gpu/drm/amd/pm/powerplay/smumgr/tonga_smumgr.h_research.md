# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/tonga_smumgr.h

## Purpose
This header defines the private Tonga SMU manager state and supporting table formats used by `tonga_smumgr.c` for SMU 7.2 discrete GPU power management.

## Important APIs/Data Structures
- `ASICID_IS_TONGA_P(wDID, bRID)` identifies selected Tonga Pro PCI device/revision combinations.
- `struct tonga_pt_defaults` holds PowerTune defaults, including SVI load-line settings, TDC controls, display CAC, BAPM gradient, and DTE transfer arrays sized by SMU72 constants.
- `struct tonga_mc_reg_entry` records one memory-clock ceiling and the associated MC register values.
- `struct tonga_mc_reg_table` mirrors the VBIOS-derived MC register table plus validity flags and SMU72 register addresses.
- `struct tonga_smumgr` embeds `struct smu7_smumgr` and carries Tonga-specific SMC DPM state, ULV data, PM fuses, PowerTune defaults, and MC register storage.

## Control Flow
The header has no runtime control flow. It establishes the memory layout used by the Tonga implementation when allocating `hwmgr->smu_backend`, building tables locally, and uploading selected portions to SMC SRAM.

## Dependencies
It includes `smu72_discrete.h`, `smu7_smumgr.h`, and `smu72.h`, so its structure definitions are tightly coupled to SMU72 firmware table layouts, SMU7 common state, and constants such as `SMU72_DISCRETE_MC_REGISTER_ARRAY_SIZE` and `MAX_AC_TIMING_ENTRIES`.

## Integration Points
`struct tonga_smumgr` is cast from `hwmgr->smu_backend` by the Tonga SMU manager functions. Its embedded `smu7_data` supplies generic SMU7 offsets and firmware state, while the SMU72-specific tables are populated from PPTable, ATOMBIOS, and hardware registers before upload.

## Risks
Because the structures mirror firmware table expectations, changes to SMU72 headers or table-size constants can break binary layout assumptions. The `validflag` bitfield is bounded by the MC register array size and should be checked if table sizes grow. The ASIC ID macro is narrow and may miss related revisions unless intentionally updated.

## Test/Build Signals
Useful build signals are successful compilation of `tonga_smumgr.c` with this header and no structure redefinition conflicts. Runtime coverage is indirect: successful allocation and use of `struct tonga_smumgr`, MC register table initialization, and PowerTune fuse population validate that the declared fields match implementation expectations.
