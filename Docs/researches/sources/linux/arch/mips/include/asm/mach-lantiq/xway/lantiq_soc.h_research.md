# Research: sources/linux/arch/mips/include/asm/mach-lantiq/xway/lantiq_soc.h

## Purpose
Declares machine-specific service entry points without implementing them here. The header defines the public contract for platform timer, reset, or firmware helpers supplied elsewhere in the architecture code.

## Important APIs/Data Structures
Declared or inline entry points: `ltq_pmu_enable()`, `ltq_pmu_disable()`.
Representative macros/constants: `_LTQ_XWAY_H__`, `SOC_ID_DANUBE1`, `SOC_ID_DANUBE2`, `SOC_ID_TWINPASS`, `SOC_ID_AMAZON_SE_1`, `SOC_ID_AMAZON_SE_2`, `SOC_ID_ARX188`, `SOC_ID_ARX168_1`, `SOC_ID_ARX168_2`, `SOC_ID_ARX182`, `SOC_ID_GRX188`, `SOC_ID_GRX168`.
Direct dependencies pulled in by the header: `lantiq.h`.

## Control Flow
The runtime control flow lives in implementation files; this header documents the callable entry points and expected sequencing between registration, configuration, enablement, and teardown operations.

## Dependencies
Depends on matching implementations in platform source files and on any included type definitions used in the function signatures.

## Integration Points
Integration points are board setup code, platform devices, or drivers that invoke these services during initialization and shutdown.

## Risks
Prototype drift between declaration and implementation can cause subtle ABI or calling-convention bugs. Call ordering also matters when APIs represent stateful platform services such as timers or reset lines.

## Test/Build Signals
Build signal is clean linkage against the corresponding object files. Runtime signals come from the platform service behaving correctly when exercised by init code or drivers.
