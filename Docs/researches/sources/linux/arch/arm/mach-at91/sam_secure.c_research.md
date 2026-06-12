# Research: sources/linux/arch/arm/mach-at91/sam_secure.c

## Purpose
- Bridges Linux code to secure-monitor or OP-TEE services needed by this SoC family for suspend or cache-control cooperation.

## Important APIs/Data Structures
- Key C entry points include sam_smccc_call, res, sam_linux_is_optee_available, sam_secure_init.
- Important file-local types include struct arm_smccc_res, struct device_node.

## Control Flow
- Initialization probes secure-world availability and subsequent helper calls package arguments into SMCCC transactions or boolean capability checks consumed by PM and cache-management code.

## Dependencies
- Direct dependencies include linux/arm-smccc.h, linux/of.h, sam_secure.h.

## Integration Points
- Integration is through the exported helpers and the directory build rules that pull this file into the ARM architecture image.

## Risks
- Secure-monitor contracts are external to Linux, so incorrect function IDs or capability assumptions fail only on the target firmware combination.

## Test/Build Signals
- Primary signals are successful compilation of this object and any exported symbols, initcalls, or descriptor registrations it contributes.
