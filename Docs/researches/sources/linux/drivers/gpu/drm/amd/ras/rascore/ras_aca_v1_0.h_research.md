# Research: sources/linux/drivers/gpu/drm/amd/ras/rascore/ras_aca_v1_0.h

## Purpose

This header defines ACA v1.0 register field extraction macros, selected MCA SMN base addresses, error-code constants, and the exported v1.0 ACA function table declaration.

## Important APIs/Data Structures

- `ACA__REG__FIELD()` extracts bit ranges from 64-bit MCA register values.
- `ACA_REG_STATUS_*`, `ACA_REG_IPID_*`, `ACA_REG_MISC0_*`, and `ACA_REG_SYND_*` macros decode status, IPID, misc, and syndrome fields.
- `ACA_EXTERROR_CODE_CE` and `ACA_EXTERROR_CODE_FAULT` define UMC extended error classifications.
- `mmSMNAID_XCD0_MCA_SMU`, `mmSMNAID_XCD1_MCA_SMU`, `mmSMNXCD_XCD0_MCA_SMU`, and `mmSMNAID_AID0_MCA_SMU` identify MCA SMN address bases.
- Declares `extern const struct ras_aca_ip_func ras_aca_func_v1_0`.

## Control Flow

- ACA v1.0 parser code includes this header and uses the macros to classify dumped MCA banks.
- Generic ACA code indirectly reaches the parser through `ras_aca_func_v1_0`.

## Dependencies

- Depends on `GENMASK_ULL` and rascore's `struct ras_aca_ip_func`.
- The bit ranges and addresses depend on ACA v1.0 hardware documentation and firmware dump layout.

## Integration Points

- Included by `ras_aca_v1_0.c`.
- The exported function table is selected by generic ACA initialization for ACA IP version 1.0.

## Risks

- Bitfield macro mistakes directly corrupt error classification and logging.
- Hardware revisions with changed MCA fields require a new parser or guarded updates rather than silent reuse.
- SMN base address constants must match the target topology.

## Test/Build Signals

- Build signal: ACA v1.0 parser compiles and resolves `ras_aca_func_v1_0`.
- Runtime signal: decoded MCA status fields match expected CE/UE/DE behavior for known injections.
