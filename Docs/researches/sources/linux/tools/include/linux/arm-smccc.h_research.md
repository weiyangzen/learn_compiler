# Research: sources/linux/tools/include/linux/arm-smccc.h

## Purpose
Defines ARM SMCCC call-value construction, owner IDs, function IDs, KVM paravirtual service IDs, TRNG IDs, and return codes.

## Important APIs/data structures
`ARM_SMCCC_CALL_VAL`, query macros such as `ARM_SMCCC_IS_FAST_CALL`, owner/function extraction macros, version constants, workaround call IDs, KVM UID registers, PTP IDs, TRNG IDs, and `SMCCC_RET_*` codes.

## Control flow
There is no runtime flow; macros compose and decompose 32-bit SMC/HVC function identifiers by shifting type, calling convention, owner, and function fields.

## Dependencies
Includes `linux/const.h` for `_AC` constant typing.

## Integration points
Used by ARM/ARM64 tooling or shared kernel-derived code that needs SMCCC numeric IDs without the full kernel arm headers.

## Risks
The file encodes a specific SMCCC version set; callers must ensure target firmware supports the IDs. Numeric fields must remain within documented masks.

## Test/build signals
Compile-time assertions can validate known call IDs and owner extraction; integration requires ARM firmware or hypervisor tests.
